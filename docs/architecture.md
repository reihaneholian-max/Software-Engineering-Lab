# Architecture worksheet

## Session 1: what is this application?
- What is an order?
سفارش، درخواست مشتری برای خرید یک محصول است. هر سفارش شامل شناسه سفارش، شناسه محصول، تعداد درخواستی، قیمت کل و وضعیت سفارش است.د.
- What does the catalog provide?
کاتالوگ فهرستی از محصولات شامل شناسه، نام، قیمت و تعداد موجودی آن‌ها را ارائه می‌دهد. همچنین تابعی برای پیدا کردن محصول بر اساس شناسه آن دارد.
- What happens if a product does not exist?
ااگر محصولی در کاتالوگ وجود نداشته باشد، سیستم خطای ValueError با پیام Product not found ایجاد می‌کند و سفارش ثبت نمی‌شود.
## Session 2: DDD (fill in with your team)
| Candidate bounded context | Responsibility | Important terms |
|---|---|---|
| Catalog | TODO | TODO |
| Ordering | TODO | TODO |
| Inventory | TODO | TODO |

**Important:** A bounded context is not automatically a separately deployed microservice. This starter is one running application.
| بخش یا محدوده مسئولیت | وظیفه و مسئولیت | اصطلاحات مهم |

| کاتالوگ (Catalog) | مدیریت محصولات و ارائه اطلاعات آن‌ها | محصول، شناسه محصول، نام، قیمت، موجودی |
| سفارش‌گذاری (Ordering) | ایجاد سفارش و بررسی موجود بودن محصول و تعداد درخواستی | سفارش، شناسه سفارش، تعداد، قیمت کل، وضعیت |
| مدیریت موجودی (Inventory) | پیگیری موجودی محصولات و بررسی تعداد قابل دسترس | موجودی، تعداد قابل دسترس، بررسی موجودی |
## Session 3: domain model
Draw Product, Order and OrderItem using diagrams.net or a simple sketch. Attach your diagram here or in `docs/`.
توضیح نمودار :  در این مدل، هر سفارش می‌تواند شامل یک یا چند آیتم سفارش باشد. هر آیتم سفارش به یک محصول مشخص در کاتالوگ اشاره می‌کند و تعداد آن محصول را مشخص می‌سازد. سفارش نیز شامل شناسه، قیمت کل و وضعیت سفارش است.
## Later sessions
Explain testing, CI and containerization choices after you learn them.
