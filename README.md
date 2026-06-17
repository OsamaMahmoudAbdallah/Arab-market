# سوق العرب (Arab Market) 🛒

A responsive Right-to-Left (RTL) e-commerce storefront user interface mockup, built as a project for the User Interface Development course at Hasoub Academy. It uses HTML5, Sass/SCSS, Bootstrap 4 RTL, jQuery, and is bundled using Webpack.

واجهة مستخدم لمتجر إلكتروني متكامل ("سوق العرب") تدعم اللغة العربية والاتجاه من اليمين إلى اليسار (RTL)، تم بناؤها كجزء من دورة تطوير واجهات المستخدم في أكاديمية حسوب. تعتمد على التقنيات الحديثة مثل Sass لتنسيق الأنماط و Webpack لتجميع الملفات.

---

## 🚀 Live Demo / العرض المحلي
The project is configured with a Webpack Development Server. To run the project locally, see the instructions below.

المشروع مجهز بخادم تطوير محلي (Webpack Dev Server). لتشغيل واستعراض المشروع محلياً، يرجى اتباع خطوات التشغيل أدناه.

---

## ✨ Features / المميزات
* **Responsive E-commerce layout / متجاوب بالكامل**: Looks gorgeous on mobiles, tablets, and desktops.
* **Interactive Homepage (`index.html`) / الصفحة الرئيسية**: Features image sliders, categorized products grids, and promotional banners.
* **Product Details (`product.html`) / صفحة تفاصيل المنتج**: Includes image galleries, detailed specifications, size/color selectors, and tabs for description/reviews.
* **Shopping Cart & Checkout (`checkout.html`) / صفحة السلة والدفع**: Allows viewing items in the cart, updating quantities, and reviewing order totals.
* **Payment Form (`payment.html`) / صفحة بيانات الدفع**: Form for billing information, shipping details, and final payment verification.
* **Search Results (`search.html`) / صفحة البحث**: Lists searched products with sidebar navigation and sorting criteria.
* **Sass/SCSS Styling / تصميم منظم**: Custom variables, helper classes, and custom layout styling under `src/scss/`.

---

## 🛠️ Technologies Used / التقنيات المستخدمة
* **Webpack 5**: Module bundler for compiling Javascript, Sass, images, and HTML templates.
* **HTML5**: Page structure.
* **Sass/SCSS**: Modular CSS writing with variables, imports, and mixins.
* **Bootstrap 4 RTL**: Framework customized for right-to-left alignment.
* **jQuery & jQuery UI**: Custom interactive components (like slider widgets and quantity selectors).
* **FontAwesome**: Icons library.

---

## 📁 Project Structure / هيكل المشروع
```bash
Arab_Market1/
├── src/                    # Source files
│   ├── css/                # Custom CSS files
│   ├── scss/               # Sass stylesheets (styles.scss, _variables.scss, etc.)
│   ├── images/             # Product and interface images
│   ├── fonts/              # Typography files
│   ├── index.js            # Main JS entry point for Webpack
│   ├── index.html          # Homepage
│   ├── product.html        # Product details page
│   ├── search.html         # Search page
│   ├── checkout.html       # Checkout / Cart page
│   ├── payment.html        # Payment Details page
│   └── contact.html        # Contact page
├── webpack.config.js       # Webpack bundle configuration
├── package.json            # Node project configuration and script commands
├── .gitignore              # Files to exclude from Git (node_modules, dist, etc.)
└── README.md               # Project documentation (This file)
```

---

## 💻 How to Run / كيف تبدأ تشغيل المشروع

### Prerequisites / المتطلبات
Make sure you have [Node.js](https://nodejs.org/) installed on your computer.

تأكد من تثبيت بيئة تشغيل [Node.js](https://nodejs.org/) على جهازك.

### Installation / التثبيت
1. Clone the repository:
   ```bash
   git clone https://github.com/YOUR_USERNAME/Arab_Market1.git
   ```
2. Navigate into the project folder and install dependencies:
   ```bash
   npm install --legacy-peer-deps
   ```
   *(We use `--legacy-peer-deps` to ensure older packages from 2020 resolve conflicts correctly).*

### Running locally / التشغيل المحلي
To start the Webpack development server, run:
```bash
npm run build
```
Once the compilation completes, open your browser and navigate to:
**http://localhost:1233/**

### Building for production / بناء نسخة الإنتاج
To bundle all assets into the optimized production-ready `dist` folder:
```bash
npx webpack --mode=production
```

---

## 📝 License / الترخيص
This project is open-source and free to use for educational purposes.

هذا المشروع مفتوح المصدر ومتاح للاستخدام للأغراض التعليمية.
