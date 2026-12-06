# Kiến trúc & Kỹ thuật Thiết kế `filament-rust` (5.x)

> Tài liệu học tập tổng hợp từ mã nguồn `filament-rust` v0.1.0 (`rust/filament/src/`) — giải thích chi tiết từng module, luồng chạy thực tế và 8 mẫu viết thư viện Rust, đối chiếu trực tiếp với **Filament PHP**.

---

## Mục lục

1. [Tổng quan kiến trúc 5 tầng & luồng `Context`](#1-tổng-quan-kiến-trúc-5-tầng--luồng-context)
2. [Giải phẫu chi tiết 11 khối module](#2-giải-phẫu-chi-tiết-11-khối-module)
3. [4 Luồng chạy thực tế (Boot → Render → Reactive RPC → Submit)](#3-4-luồng-chạy-thực-tế)
4. [8 Mẫu thiết kế bỏ túi khi tự viết thư viện Rust](#4-8-mẫu-thiết-kế-bỏ-túi-khi-tự-viết-thư-viện-rust)

---

## 1. Tổng quan kiến trúc 5 tầng & luồng `Context`

Cấu trúc file trong [`rust/filament/src/`](./filament/src) đi theo đúng thứ tự bạn khai báo giao diện: **App → Panel → Page → Component → Form / Field → Context & FormState**.

```mermaid
flowchart TD
    App["App của bạn (demo/src/app.rs)"] --> Lib["Tầng 1: lib.rs — Cửa chính Public API"]
    Lib --> Panel["Tầng 2: panel.rs — Route, Middleware & Kiểm tra boot()"]
    Lib --> Page["Tầng 2: page.rs — Render trang & Điều phối RPC /methods"]

    Panel --> Page
    Page --> Comp["Tầng 3: schema.rs — Component(Inner) đệ quy"]
    SecText["Tầng 3: section.rs & text.rs"] --> Comp

    Comp --> Form["Tầng 4: form.rs — fill_using, submit<T>, hooks"]
    Comp --> Field["Tầng 4: field.rs — FieldBase & enum Field"]
    Field --> Inputs["Tầng 4: forms.rs (macro) -> text_input.rs & select.rs"]
    Field --> PropHook["Tầng 4: prop.rs (Prop<T>) & after_state_updated.rs"]

    Form --> State["Tầng 5: state.rs — FormState Arc<Mutex<Map>>"]
    PropHook --> Context["Tầng 5: context.rs — Context (Request + FormState + old)"]
    Context --> State
```

### Cách `Context` và `FormState` truyền dữ liệu an toàn đa luồng

Thay vì truyền nhiều tham số rời rạc dễ vướng mượn/trả (lifetime) trong Rust, thư viện gom mọi ngữ cảnh runtime vào 1 struct [`Context`](./filament/src/context.rs) duy nhất dùng `Arc`:

```mermaid
flowchart LR
    Req["Request (Arc<Request>)"] --> Ctx["Context (context.rs)"]
    State["FormState: Arc<Mutex<Map>> (state.rs)"] --> Ctx
    Old["old: Value (context.rs)"] --> Ctx

    Ctx --> Callbacks["Callback: fill_using, options_using, after_state_updated, submit"]
```

- Đọc thông tin request (ví dụ user đang đăng nhập): `context.request()`
- Đọc giá trị ô khác trong form: `context.state().get_str("country")`
- Sửa giá trị ô khác trong `after_state_updated`: `context.state().set("city", Value::Null)` (gọi được qua `&self` nhờ `Arc<Mutex<...>>`)
- Đọc giá trị trước khi user sửa: `context.old()`

---

## 2. Giải phẫu chi tiết 11 khối module

### Tầng 1 · Cửa chính Public API

#### 1. [`lib.rs`](./filament/src/lib.rs) — Cửa chính của crate (`pub mod / pub use`)

```rust
pub mod forms;
pub mod schema;
mod context;
mod page;
mod panel;

pub use context::Context;
pub use page::Page;
pub use panel::Panel;
```

- **Vai trò:**
  - Khai báo toàn bộ module con của crate và quyết định thứ gì được mở ra ngoài.
  - App bên ngoài chỉ dùng `filament::Panel`, `filament::Page`, `filament::Context`, `filament::schema::*`, `filament::forms::*`.
- **Bài học thiết kế thư viện Rust:** Giữ danh sách module `pub` càng nhỏ càng tốt. Khi module là private (`mod page;`) rồi `pub use page::Page;`, bạn thoải mái tách hoặc gộp file nội bộ mà không gây breaking change.
- **Tương đương trong Filament PHP:** Giống bộ namespace/facade công khai của Filament PHP (`Filament\Panel`, `Filament\Pages\Page`, `Filament\Forms\Components\*`) — ẩn cấu trúc file nội bộ phía sau để người dùng import gọn.

---

### Tầng 2 · Điều phối HTTP, Route & RPC

#### 2. [`panel.rs`](./filament/src/panel.rs) — `struct Panel` (`pub struct + ServiceProvider`)

```rust
#[derive(Clone, Debug)]
pub struct Panel {
    id: String,
    path: String,
    brand_name: String,
    vite_theme: Option<String>,
    middleware: MiddlewareGroup,
    pages: Vec<Arc<Page>>,
}
```

- **Vai trò:**
  - Implement `ServiceProvider::register()`: tự gắn `GET /{panel}`, `GET /{page}`, `POST /{page}/forms/{key}`, `POST /{page}/methods`.
  - Implement `ServiceProvider::boot()`: gom toàn bộ `Panel::problems()` → `Page::method_problems()` → `Form::problems()` để chặn app chạy nếu cấu hình sai.
  - Bọc `Page` trong `Arc<Page>` để chia sẻ chung giữa các route `GET` và `POST /methods` mà không copy.
- **Bài học thiết kế thư viện Rust:** Kiểm tra cấu hình sai ngay lúc `boot()` (fail-fast) và gom đủ danh sách lỗi theo vị trí (`panel "admin", page "settings", ...`) thay vì đợi tới khi user bấm vào mới panic.
- **Tương đương trong Filament PHP:** Tương đương `AdminPanelProvider` (`Filament\Panel`) — nhưng thay vì đăng ký vào `FilamentManager` global rồi chạy middleware set currentPanel, mỗi `Panel` trong Rust tự gắn cụm route và giữ cấu hình riêng bằng closure `move`.

#### 3. [`page.rs`](./filament/src/page.rs) — `struct Page` & `Page::call()` (`pub struct / pub(crate)`)

```rust
enum Render {
    Nothing,
    Keys(Vec<String>),
    Form,
}

pub(crate) async fn call(
    &self, context: Context, url: &str, request: MethodRequest
) -> laravel::Result<Option<Value>>
```

- **Vai trò:**
  - Dựng `PageProps { title, methods_url, schema }` khi render trang.
  - Tạo danh sách `Callable` (địa chỉ dạng `settings.city` hoặc `preview`) và kiểm tra trùng/thiếu `key()` trong `method_problems()`.
  - Trong `call()`: phân tách method đọc (trả `{ result }`, bỏ thay đổi state) và `afterStateUpdated` (chạy hook tuần tự, tính diff state, quyết định `Render::Form` hay `Render::Keys`).
- **Bài học thiết kế thư viện Rust:** Dùng `enum Render { Nothing, Keys(Vec<String>), Form }` với phép hợp `Render::and()` để gộp yêu cầu render lại từ nhiều field thay đổi cùng lúc — rõ ràng hơn hẳn cờ boolean rời rạc.
- **Tương đương trong Filament PHP:** Giống một `Filament\Pages\Page` kết hợp vòng đời Livewire: nhận action từ trình duyệt → chạy hook `afterStateUpdated()` → tính lại state → re-render cả form hoặc chỉ các component chỉ định (`partiallyRenderComponentsAfterStateUpdated()`).

---

### Tầng 3 · Cây Schema Đệ quy & Đa hình không kế thừa

#### 4. [`schema.rs`](./filament/src/schema.rs) — `Component(pub(crate) Inner)` (`Newtype + pub(crate) enum`)

```rust
#[derive(Clone, Debug)]
pub struct Component(pub(crate) Inner);

pub(crate) enum Inner {
    Node {
        kind: String,
        key: Option<String>,
        props: Props,
        schema: Vec<Component>,
        methods: BTreeMap<String, Method>,
    },
    Form(Form),
    Field(Field),
}
```

- **Vai trò:**
  - Newtype `Component` bọc `enum Inner` (internal) để gom `Section`, `Text`, `Form`, `Field` và Custom Component vào chung một `Vec<Component>`.
  - Hỗ trợ `Component::render_using()` cho props động và `Component::method::<A, R>()` để React gọi RPC lên server.
  - `render()` trả `Pin<Box<dyn Future<...> + Send + 'a>>` (`Box::pin`) để phá vỡ giới hạn kích thước khi đệ quy async.
- **Bài học thiết kế thư viện Rust:** Bọc enum nội bộ sau một Newtype `pub struct Component(pub(crate) Inner)` giúp bạn tự do thêm nhánh mới vào `Inner` sau này mà code người dùng không bị lỗi exhaustive `match`.
- **Tương đương trong Filament PHP:** Thay cho cây `Filament\Schemas\Schema` và lớp cha trừu tượng `Filament\Schemas\Components\Component` (kế thừa bằng `extends`) — Rust gom tất cả vào một `enum Inner` rồi chuyển đổi bằng `From` / `Into`.

#### 5. [`section.rs`](./filament/src/schema/section.rs) & [`text.rs`](./filament/src/schema/text.rs) (`pub struct + private *Props`)

```rust
#[derive(Serialize)]
struct SectionProps {
    heading: String,
    #[serde(skip_serializing_if = "Option::is_none")]
    description: Option<String>,
}

impl From<Section> for Component { ... }
```

- **Vai trò:**
  - Mỗi component nằm đúng 1 file riêng; builder công khai (`Section`, `Text`) tách biệt hoàn toàn với DTO JSON nội bộ (`SectionProps`, `TextProps`).
  - Nhận danh sách con bằng `impl IntoIterator<Item = impl Into<Component>>` để nhận được mảng, `Vec` hay iterator.
  - Tự chuyển về `Component` qua `impl From<Section> for Component`.
- **Bài học thiết kế thư viện Rust:** Không gắn `#[derive(Serialize)]` thẳng lên struct builder public; tách ra `*Props` private để API Rust và JSON contract có thể tiến hóa độc lập.
- **Tương đương trong Filament PHP:** Tương đương `Filament\Schemas\Components\Section` và `Text`. Điểm khác là Filament PHP render trực tiếp ra Blade view, còn Rust biến cấu hình builder thành struct `*Props` để gửi JSON xuống React.

---

### Tầng 4 · Forms, Macro Composition & Thuộc tính động

#### 6. [`form.rs`](./filament/src/forms/form.rs) — `struct Form` (`pub struct + Type Erasure`)

```rust
type FillFn = Arc<dyn Fn(Context) -> BoxFuture<Value> + Send + Sync>;
type SubmitFn = Arc<dyn Fn(Context, Map<String, Value>) -> BoxFuture<()> + Send + Sync>;

pub fn submit<T, F, Fut>(mut self, submit: F) -> Self
where
    T: DeserializeOwned + Send + 'static,
    ...
```

- **Vai trò:**
  - Xóa kiểu generic `<T>` ngay tại `fill_using()` và `submit()` bằng `serde_json`, nên `Form` không bị biến thành `Form<T>` và nhét chung được vào cây Schema.
  - `submitted_state()` chạy vòng lặp cố định (fixed-point loop) để reset mọi field `disabled` về `initial_state()` — kể cả khi field `disabled` phụ thuộc field khác.
  - `run_hooks()` chạy `after_state_updated` theo thứ tự thay đổi cuối cùng, kèm `Context::old()`; `changed_state()` lọc ra đúng các field thực sự đổi.
- **Bài học thiết kế thư viện Rust:** Muốn lưu nhiều callback với các struct dữ liệu `T` khác nhau trong cùng một `Vec`, hãy đặt generic `<T>` lên hàm builder rồi xóa kiểu về `serde_json::Value`/`Map` ở bên trong struct.
- **Tương đương trong Filament PHP:** Tương đương `$this->form` (`Filament\Schemas\Components\Form`) cùng `->fill()`, `->getState()` và cơ chế bảo vệ `disabled()` / `hidden()` — tự động loại bỏ các field không hợp lệ và ép kiểu về struct `Settings` khi submit.

#### 7. [`field.rs`](./filament/src/forms/field.rs) — `FieldBase` & `enum Field` (`pub(crate) struct / enum`)

```rust
pub(crate) struct FieldBase {
    pub(crate) name: String,
    pub(crate) label: Prop<String>,
    pub(crate) required: Prop<bool>,
    pub(crate) disabled: Prop<bool>,
    pub(crate) hidden: Prop<bool>,
    pub(crate) after_state_updated: Option<AfterStateUpdated>,
    pub(crate) live: Option<Live>,
    pub(crate) partial_render: PartialRender,
}
```

- **Vai trò:**
  - Giữ toàn bộ dữ liệu chung của mọi field trong `FieldBase` thay vì lặp lại ở từng struct.
  - `enum Field { TextInput(TextInput), Select(Select) }` điều phối `hydrate()`, `dehydrate()`, `default()`, `validate()`, `methods()`, `props()`.
  - Nếu field `hidden == true`, `props()` trả `None` để frontend giữ chỗ `Node` nhưng không gửi dữ liệu nhạy cảm hay validate/submit.
- **Bài học thiết kế thư viện Rust:** Composition (nhúng `FieldBase`) + closed enum giúp compiler ép bạn xử lý đủ mọi nhánh khi thêm field mới như `DatePicker` hay `Checkbox`.
- **Tương đương trong Filament PHP:** Tương đương lớp cơ sở `Filament\Forms\Components\Field` (chứa `label`, `required`, `disabled`, `hidden`, `live()`, `afterStateUpdated()`, `hydrate`/`dehydrate`).

#### 8. [`forms.rs`](./filament/src/forms.rs), [`text_input.rs`](./filament/src/forms/text_input.rs) & [`select.rs`](./filament/src/forms/select.rs) (`macro_rules! + pub struct`)

```rust
macro_rules! field_builders {
    ($field:ty) => {
        impl $field {
            pub fn label(mut self, ...) -> Self { ... }
            pub fn live(mut self) -> Self { ... }
            ...
        }
    };
}

// trong text_input.rs & select.rs:
field_builders!(Select);
```

- **Vai trò:**
  - `macro_rules! field_builders!` sinh hàng loạt inherent methods lên `TextInput` và `Select` để app gọi thẳng `.label().required().live()` mà không phải import trait.
  - `TextInput`: kiểm tra type, `required`, `max_length`, `email` (kết hợp `laravel::validation::Rule`).
  - `Select`: hỗ trợ `options` tĩnh, `options_using`, `search_using` + `option_label_using` (kèm `BTreeSet` chống spam trùng và dừng ngay ở phần tử lỗi đầu tiên).
- **Bài học thiết kế thư viện Rust:** Khi nhiều struct cần cùng bộ builder method mà bạn không muốn ép người dùng `use MộtTraitNàoĐó`, Composition (`FieldBase`) + `macro_rules!` là cặp đôi cực kỳ gọn.
- **Tương đương trong Filament PHP:** Tương đương bộ PHP Traits trong Filament PHP (`HasLabel`, `HasHelperText`, `CanBeDisabled`, `CanBeLive`...) được `use` vào `TextInput` và `Select`.

#### 9. [`prop.rs`](./filament/src/forms/prop.rs) & [`after_state_updated.rs`](./filament/src/forms/after_state_updated.rs) (`pub(crate) enum / struct`)

```rust
pub(crate) enum Prop<T> {
    Value(T),
    Using(UsingFn<T>),
}

impl<T: fmt::Debug> fmt::Debug for Prop<T> { ... }
```

- **Vai trò:**
  - `Prop<T>` biểu diễn mọi cấu hình có thể tĩnh hoặc tính lại mỗi request theo `Context`.
  - Tự cài tay `impl Debug` và `impl Clone` cho `Prop<T>` để không làm hỏng `#[derive(Clone, Debug)]` của `Select`/`TextInput`/`Form`.
  - `AfterStateUpdated` gói hook async `Fn(Context) -> Result<()>` và khai báo `METHOD = "afterStateUpdated"`.
- **Bài học thiết kế thư viện Rust:** Khi struct của bạn chứa `Arc<dyn Fn(...)>`, đừng bỏ `#[derive(Debug)]` — hãy bọc closure thành một kiểu nhỏ (`Prop`, `Method`, `AfterStateUpdated`) rồi viết tay 5 dòng `impl fmt::Debug`.
- **Tương đương trong Filament PHP:** Chính là cặp `string | Closure $label` và `$this->evaluate($this->label)` cùng callback `->afterStateUpdated(fn (...) => ...)` rất quen thuộc trong Filament PHP.

---

### Tầng 5 · Ngữ cảnh & Trạng thái chia sẻ đa luồng

#### 10. [`context.rs`](./filament/src/context.rs) — `struct Context` (`pub struct` với `Arc<Request>`)

```rust
#[derive(Clone, Debug)]
pub struct Context {
    request: Arc<Request>,
    state: FormState,
    old: Value,
}
```

- **Vai trò:**
  - Là tham số duy nhất mà mọi callback nhận vào (kèm input riêng như `search` hoặc `arguments`).
  - Cho phép đọc `Request` hiện tại (`.request()`), đọc/ghi `FormState` (`.state()`), và đọc giá trị cũ (`.old()`) trong `after_state_updated`.
  - `Context::with_state()` tạo bản copy state riêng cho callback mà vẫn dùng chung `Arc<Request>`.
- **Bài học thiết kế thư viện Rust:** Gom mọi ngữ cảnh runtime vào một struct `Context` có các field private để sau này thêm thông tin mới (ví dụ record hay action) mà không phá chữ ký callback cũ.
- **Tương đương trong Filament PHP:** Thay cho cơ chế tự inject biến theo tên trong Closure của Filament PHP (`Get $get`, `Set $set`, `$old`, `$state`, `request()`) — Rust gom hết vào 1 biến `context` (`context.state()`, `context.old()`, `context.request()`).

#### 11. [`state.rs`](./filament/src/forms/state.rs) — `FormState` (`Arc<Mutex<Map<String, Value>>>`)

```rust
#[derive(Clone, Debug, Default)]
pub struct FormState(Arc<Mutex<Map<String, Value>>>);

pub fn get(&self, name: &str) -> Value
pub fn set(&self, name: impl Into<String>, value: impl Into<Value>)
```

- **Vai trò:**
  - Bọc `Map<String, Value>` trong `Arc<Mutex<...>>` để nhiều biến/async block cùng chia sẻ và sửa được qua `&self` (Interior Mutability).
  - Xử lý `PoisonError::into_inner()` để map vẫn dùng được kể cả khi có panic nhẹ trước đó.
  - Mỗi callback nhận `snapshot()` riêng khi resolve `Prop<T>`, nên thay đổi state chỉ có hiệu lực trong đúng luồng hook được phép.
- **Bài học thiết kế thư viện Rust:** Kết hợp `Arc` (nhiều chủ sở hữu) + `Mutex` (sửa an toàn qua `&self`) khi callback của user cần gọi `context.state().set(...)` bên trong `async move`.
- **Tương đương trong Filament PHP:** Tương đương biến `$state` (Livewire `$this->data`) và cặp hàm `$get(...)` / `$set(...)` thao tác lên dữ liệu form trong Filament PHP, nhưng có kiểm soát luồng đọc/ghi nghiêm ngặt.

---

## 3. 4 Luồng chạy thực tế

### Tổng quan tương tác theo 3 luồng HTTP chính

```mermaid
sequenceDiagram
    participant Browser as Browser
    participant Panel as Panel & Page
    participant Form as Form & Field
    participant App as Code App (Settings)

    Note over Browser,App: Luồng 2 · Mở trang (GET /admin/settings)
    Browser->>Panel: GET /admin/settings
    Panel->>Form: initial_state()
    Form->>App: fill_using(ctx)
    App-->>Form: Trả Settings ban đầu
    Form-->>Panel: Hydrate + resolve Prop<T> -> cây Node JSON
    Panel-->>Browser: Trả trang Inertia

    Note over Browser,App: Luồng 3 · Reactive RPC (POST /admin/settings/methods)
    Browser->>Panel: POST /methods (component, method, state, updated, old)
    Panel->>Form: submitted_state() — lọc key lạ, reset field disabled
    alt Method ĐỌC (search / custom .method())
        Form->>App: Gọi hàm đọc
        App-->>Browser: Trả { result } (bỏ qua sửa state, không render lại)
    else Method GHI (afterStateUpdated của live())
        Form->>App: run_hooks() theo thứ tự sửa cuối + Context::old()
        App-->>Form: context.state().set("city", null)
        Form-->>Browser: Trả state diff + schema hoặc nodes (partial render)
    end

    Note over Browser,App: Luồng 4 · Submit Form (POST /admin/settings/forms/settings)
    Browser->>Panel: POST /forms/settings (JSON input)
    Panel->>Form: handle_submit()
    Form->>Form: submitted_state() -> bỏ qua disabled/hidden -> validate -> dehydrate
    Form->>App: Decode JSON thành Settings -> submit(ctx, settings)
    App-->>Browser: Lưu xong, Redirect::back()
```

---

### Chi tiết từng bước của cả 4 luồng

#### Luồng 1: Boot & Fail-fast (`register()` → `boot()`)
> **Mục tiêu:** Khi Laravel Rust khởi động, `Panel` tự đăng ký toàn bộ route và tự kiểm tra mọi cấu hình lỗi (`problems()`) để dừng app ngay lập tức nếu dev cấu hình sai.

1. **`Application::configure().with_providers(...)`** ([`demo/src/app.rs`](./demo/src/app.rs)) — App đăng ký các `filament::Panel` như các `ServiceProvider` độc lập.
2. **`Panel::register(&self, app: &mut Registrar)`** ([`panel.rs`](./filament/src/panel.rs)) — Bọc toàn bộ route trong `panel.middleware`, redirect `/{panel}` về trang đầu tiên, gắn `GET /{page}` cho mỗi page đầu tiên không trùng slug.
3. **`register_form()` + `register_methods()`** ([`panel.rs`](./filament/src/panel.rs)) — Tự động tạo `POST /{page}/forms/{key}` cho mỗi form và một cổng `POST /{page}/methods` dùng chung cho cả trang.
4. **`Panel::problems() -> Vec<String>`** ([`panel.rs`](./filament/src/panel.rs)) — Bắt trùng slug page trong panel, trùng key form trên cùng trang, và gọi xuống `page.method_problems()` (thiếu `key()` hoặc trùng địa chỉ component).
5. **`Form::problems()` → `Field::problems()`** ([`form.rs`](./filament/src/forms/form.rs), [`field.rs`](./filament/src/forms/field.rs)) — Bắt trùng tên field, `Select` có `search_using` mà thiếu `option_label_using`, `multiple()` lại đặt `default()`, hoặc `partial_render` trỏ sai key.
6. **`ServiceProvider::boot(&self, _app)`** ([`panel.rs`](./filament/src/panel.rs)) — Trả `Err` kèm danh sách đầy đủ vị trí từng lỗi (`panel "admin", page "settings", ...`) để app dừng ngay khi start. Dùng `std::future::ready(...)` vì hàm kiểm tra chạy đồng bộ.

#### Luồng 2: Render trang (`GET /{panel}/{slug}`)
> **Mục tiêu:** Chuyển cây Rust `Page → Component(Inner)` thành cây JSON `Node { type, key, hidden, props, schema }` gửi qua Inertia cho React render.

1. **`Page::props(&url, &Context::new(request))`** ([`panel.rs`](./filament/src/panel.rs), [`page.rs`](./filament/src/page.rs)) — Tạo `Context` bọc `Arc<Request>` và khởi tạo `Scope { context, url, state: None }`.
2. **`render_all()` ⇄ `Component::render()`** ([`schema.rs`](./filament/src/schema.rs)) — `Component::render()` trả về `Pin<Box<dyn Future + Send + 'a>>` (`Box::pin`) để đệ quy async qua các lớp `Section` lồng nhau.
3. **`Inner::Node → Props::Render`** ([`schema.rs`](./filament/src/schema.rs)) — Nếu tạo bằng `Component::render_using()`, callback chạy với `Context` chứa state của form bao quanh nó (hoặc rỗng nếu ngoài form).
4. **`Form::initial_state(&context)`** ([`schema.rs`](./filament/src/schema.rs), [`form.rs`](./filament/src/forms/form.rs)) — Chạy `fill_using`, ghép với `field.default()` và gọi `field.hydrate()` (vd: ép số ID thành string cho `Select`, ép `null` thành `[]` cho multiple `Select`).
5. **`Scope { state: Some(&state), .. }`** ([`schema.rs`](./filament/src/schema.rs)) — Mọi component nằm sâu trong `Form` đều nhận tham chiếu `&FormState` này mà không tốn copy qua các tầng layout.
6. **`Field::props(context, state)`** ([`field.rs`](./filament/src/forms/field.rs)) — Đánh giá toàn bộ `Prop<T>` (`label`, `required`, `disabled`, `hidden`). Nếu `hidden == true` thì trả `props: None` để giữ chỗ nhưng giấu hoàn toàn dữ liệu khỏi trình duyệt.

#### Luồng 3: Reactive RPC (`POST /{page}/methods`)
> **Mục tiêu:** Một endpoint `POST /{page}/methods` xử lý cả **Method chỉ đọc** (`search`, custom `.method()`) lẫn **Method ghi** (`afterStateUpdated` của `live()`).

1. **`require_json()` → `MethodRequest`** ([`panel.rs`](./filament/src/panel.rs)) — Từ chối `415` nếu không phải JSON; parse `{ component, method, arguments, state, updated, old }`.
2. **`Page::callables()` + `find(address)`** ([`page.rs`](./filament/src/page.rs)) — Tìm component theo địa chỉ (`settings.country` hoặc `preview`) và tra method tương ứng trong `BTreeMap`; không có trả `404`.
3. **`Form::submitted_state()`** ([`page.rs`](./filament/src/page.rs), [`form.rs`](./filament/src/forms/form.rs)) — Lọc bỏ key lạ, chạy vòng lặp cố định khôi phục mọi field `disabled` về giá trị ban đầu của server.
4. **Rẽ nhánh Đọc vs Ghi** ([`page.rs`](./filament/src/page.rs), [`form.rs`](./filament/src/forms/form.rs)):
   - **Nhánh ĐỌC (`function.call(called, arguments)`):** Với `search` hoặc custom `.method()`: chạy hàm, trả `{ "result": ... }`, **bỏ qua mọi sửa đổi state** và không render lại (tránh race condition khi user vừa gõ search vừa sửa field khác).
   - **Nhánh GHI (`Form::run_hooks()` + `changed_state()`):** Chạy `after_state_updated` cho từng field trong `updated` theo thứ tự sửa cuối, truyền `Context::old()`, bỏ qua field `disabled`/`hidden` rồi tính diff `state`.
5. **`Render::and()` → `render_all` / `render_keys`** ([`page.rs`](./filament/src/page.rs)) — Chỉ nhánh ghi mới render lại: nếu mọi field đổi dùng `partially_render*` → chỉ render các key qua `render_keys()` (`nodes`); chỉ cần một field đòi cả form → render toàn bộ `schema`.

#### Luồng 4: Submit Form (`POST /{page}/forms/{key}`)
> **Mục tiêu:** Khi user bấm Save gửi `POST /{page}/forms/{key}`, server làm sạch state, validate tuần tự, dehydrate và giải mã JSON về đúng struct `T` của app.

1. **`require_json()` → `request.parse()`** ([`panel.rs`](./filament/src/panel.rs)) — Đọc JSON body thành `Map<String, Value>`; body rỗng hoặc không phải object được hiểu là map rỗng.
2. **`Form::submitted_state(&context, input)`** ([`form.rs`](./filament/src/forms/form.rs)) — Drop mọi key không nằm trong form (chống mass-assignment) và ép mọi field `disabled` về giá trị gốc từ `initial_state()`.
3. **`field.resolve(context, state)`** ([`form.rs`](./filament/src/forms/form.rs)) — Resolve `Prop<T>` của từng field: nếu `resolved.disabled || resolved.hidden` thì bỏ qua, không validate và không đưa vào kết quả submit.
4. **`Field::validate()` → `InvalidInput` (422)** ([`text_input.rs`](./filament/src/forms/text_input.rs), [`select.rs`](./filament/src/forms/select.rs)) — `Select` kiểm tra: đúng shape → `required` → chống trùng bằng `BTreeSet` → dừng ở phần tử lỗi đầu tiên khi gọi `option_label`. Lỗi gom về `InvalidInput` (422).
5. **`Field::dehydrate(value)`** ([`field.rs`](./filament/src/forms/field.rs), [`form.rs`](./filament/src/forms/form.rs)) — Đổi chuỗi rỗng `""` của `TextInput` thành `Value::Null` giống hành vi mặc định trong Filament PHP (nên struct nhận dữ liệu dùng `Option<String>`).
6. **`serde_json::from_value::<T>()` → `submit(ctx, T)`** ([`form.rs`](./filament/src/forms/form.rs)) — Decode JSON Map thành struct `T` (vd: `Settings`) rồi chạy closure của app; xong trả `Redirect::back()`. *(Dữ liệu user nhập sai → 422; struct `T` của dev khai báo sai kiểu → 500.)*

---

## 4. 8 Mẫu thiết kế bỏ túi khi tự viết thư viện Rust

### 1. Newtype giấu ruột: `Component(pub(crate) Inner)` (`Thiết kế API` · [`schema.rs`](./filament/src/schema.rs))
```rust
pub struct Component(pub(crate) Inner);
pub(crate) enum Inner { Node { .. }, Form(Form), Field(Field) }
```
- **Khi nào áp dụng:** Dùng khi cần đa hình đóng kín nội bộ nhưng không muốn public `enum` khiến app bị gãy code mỗi lần bạn thêm biến thể mới.

### 2. Đóng cho lõi, Mở cho mở rộng: Closed Enum + Open Node (`Thiết kế API` · [`schema.rs`](./filament/src/schema.rs), [`field.rs`](./filament/src/forms/field.rs))
```rust
Inner::Node { kind, props, .. } // Mọi custom component
Inner::Field(Field)             // TextInput | Select
```
- **Khi nào áp dụng:** Dùng khi phần lõi cần khớp chặt chẽ ở compiler (`Field`) nhưng vẫn muốn người dùng tạo component tùy biến bằng `Component::new` / `render_using`.

### 3. `Prop<T>` + Tự cài tay `Debug` & `Clone` (`Thiết kế API` · [`prop.rs`](./filament/src/forms/prop.rs))
```rust
pub(crate) enum Prop<T> { Value(T), Using(UsingFn<T>) }
impl<T: fmt::Debug> fmt::Debug for Prop<T> { .. }
```
- **Khi nào áp dụng:** Dùng khi một cấu hình vừa nhận giá trị tĩnh (`.label("City")`) vừa nhận callback động (`.label_using(...)`) mà vẫn giữ được `#[derive(Debug)]` trên struct cha.

### 4. Composition (`FieldBase`) + `macro_rules!` (`Macro & Chuẩn hóa` · [`forms.rs`](./filament/src/forms.rs), [`field.rs`](./filament/src/forms/field.rs))
```rust
macro_rules! field_builders { ($field:ty) => { impl $field { .. } }; }
field_builders!(Select);
```
- **Khi nào áp dụng:** Dùng khi nhiều struct chia sẻ hàng chục builder method giống nhau và bạn muốn chúng là inherent method (không bắt người dùng import thêm trait).

### 5. Type Erasure cho Generic Callback (`Ownership & Async` · [`form.rs`](./filament/src/forms/form.rs), [`schema.rs`](./filament/src/schema.rs))
```rust
type SubmitFn = Arc<dyn Fn(Context, Map<String, Value>) -> BoxFuture<()> + Send + Sync>;
```
- **Khi nào áp dụng:** Dùng khi hàm builder cần nhận kiểu `T` bất kỳ từ người dùng (`.submit(|_, s: Settings| ...)`) nhưng struct chứa nó phải đồng nhất kiểu để lưu vào `Vec`.

### 6. Interior Mutability với `Arc<Mutex<T>>` (`Ownership & Async` · [`state.rs`](./filament/src/forms/state.rs))
```rust
pub struct FormState(Arc<Mutex<Map<String, Value>>>);
pub fn set(&self, name: impl Into<String>, value: impl Into<Value>)
```
- **Khi nào áp dụng:** Dùng khi nhiều closure async hoặc callback chia sẻ chung một trạng thái và cần sửa được giá trị chỉ qua tham chiếu `&self`.

### 7. Gom tham số vào 1 struct `Context` chống Breaking Change (`Thiết kế API` · [`context.rs`](./filament/src/context.rs))
```rust
pub struct Context { request: Arc<Request>, state: FormState, old: Value }
```
- **Khi nào áp dụng:** Luôn đóng gói dữ liệu ngữ cảnh vào một struct riêng có field private cho callback người dùng — thêm field mới không làm vỡ code cũ.

### 8. Hàng rào Lints nghiêm ngặt ngay trong `Cargo.toml` (`Macro & Chuẩn hóa` · [`Cargo.toml`](./filament/Cargo.toml))
```toml
[lints.rust]
missing_debug_implementations = "warn"
missing_docs = "warn"
unsafe_code = "forbid"
[lints.clippy]
pedantic = { level = "warn", priority = -1 }
```
- **Khi nào áp dụng:** Bật ngay từ ngày đầu tạo crate để compiler tự động nhắc viết docs, `Debug`, `#[must_use]` và giữ code đồng đều.
