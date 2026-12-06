# Shoe Savvy — Modern Shoe E-Commerce Platform

A modern, responsive shoe e-commerce website built with React and Vite. Shoe Savvy provides a polished shopping experience with dedicated collections for men, women, and sports footwear, product details, authentication, and shopping cart functionality.

## Features

- Responsive and modern storefront
- Men, women, and sports shoe collections
- Individual product detail pages
- User signup interface
- Shopping cart experience
- Contact page
- Redux-based application state management
- Appwrite integration support
- EmailJS integration for email functionality
- React Router-based navigation
- Reusable navigation and footer components
- Toast notifications
- Optimized Vite development and build workflow

## Tech Stack

| Technology | Purpose |
|---|---|
| React 18 | UI development |
| Vite 5 | Development server and production builds |
| React Router DOM | Application routing |
| Redux Toolkit | Predictable application state management |
| React Redux | React–Redux integration |
| Appwrite | Backend and authentication services |
| EmailJS | Contact email functionality |
| React Toastify | Toast notifications |
| ESLint | Code linting |
| CSS | Responsive styling |

## Application Routes

| Route | Description |
|---|---|
| `/` | Home page |
| `/men` | Men's shoe collection |
| `/women` | Women's shoe collection |
| `/sports` | Sports footwear collection |
| `/contact` | Contact page |
| `/shoe/:id` | Individual shoe details |
| `/signup` | Account registration |
| `/addtocart` | Shopping cart |

## Project Structure

```text
Shoe-Savvy-A-Modern-Shoe-E-Commerce-Platform/
├── public/
│   ├── images/          # Public product and website images
│   └── video/           # Video assets
├── src/
│   ├── appwrite/        # Appwrite configuration
│   ├── assets/          # Bundled application assets
│   ├── components/      # Pages and reusable UI components
│   │   ├── Home/
│   │   ├── Men/
│   │   ├── Women/
│   │   └── Sports/
│   ├── store/           # Redux store and authentication slice
│   ├── App.jsx          # Root application component
│   ├── Layout.jsx       # Shared application layout
│   └── main.jsx         # Router and application entry point
├── index.html
├── package.json
└── vite.config.js
```

## Prerequisites

Install the following before running the project:

- Node.js 18 or newer
- npm or a compatible Node.js package manager
- An Appwrite project for backend features
- EmailJS credentials if email functionality is enabled

## Installation

1. Clone the repository:

```bash
git clone https://github.com/digambar78/Shoe-Savvy-A-Modern-Shoe-E-Commerce-Platform.git
```

2. Enter the project directory:

```bash
cd Shoe-Savvy-A-Modern-Shoe-E-Commerce-Platform
```

3. Install dependencies:

```bash
npm install
```

## Running the Project

Start the development server:

```bash
npm run dev
```

Vite will print the local URL, typically:

```text
http://localhost:5173
```

## Available Scripts

```bash
npm run dev      # Start the development server
npm run build    # Create a production build
npm run preview  # Preview the production build
npm run lint     # Run ESLint
```

## Production Build

Generate the optimized build:

```bash
npm run build
```

The output will be available in the `dist` directory.

Preview the build locally:

```bash
npm run preview
```

## Environment Configuration

Create environment variables using a `.env` file for external services. Keep sensitive credentials out of source control and do not expose private API keys in browser-side variables.

Example variables:

```env
VITE_APPWRITE_ENDPOINT=https://cloud.appwrite.io/v1
VITE_APPWRITE_PROJECT_ID=your_project_id
VITE_EMAILJS_SERVICE_ID=your_service_id
VITE_EMAILJS_TEMPLATE_ID=your_template_id
VITE_EMAILJS_PUBLIC_KEY=your_public_key
```

Update the configuration under `src/appwrite/` and any EmailJS implementation to use these variables.

## Development Guidelines

- Place reusable components inside `src/components`
- Keep Redux state in `src/store`
- Add route definitions in `src/main.jsx`
- Keep shared styling organized in `src/css`, `src/index.css`, and `src/App.css`
- Store static public assets in `public`
- Run linting before opening a pull request
- Never commit credentials or environment secrets

## Deployment

The project can be deployed to platforms that support Vite applications, including:

- GitHub Pages
- Netlify
- Vercel
- Cloudflare Pages
- Static hosting services

For GitHub Pages, review `vite.config.js` and configure the appropriate Vite `base` path before deployment.

## Contributing

1. Fork the repository
2. Create a feature branch:

```bash
git checkout -b feature/your-feature-name
```

3. Commit the changes:

```bash
git commit -m "Add your feature"
```

4. Push the branch:

```bash
git push origin feature/your-feature-name
```

5. Open a pull request

## License

No license has been specified for this project. Add a license file before production use if redistribution or contribution terms are required.

## Author

**Digambar Dandgavhal**  
GitHub: [@digambar78](https://github.com/digambar78)
