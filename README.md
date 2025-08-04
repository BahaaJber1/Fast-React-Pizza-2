# Fast React Pizza

A modern pizza ordering app built with React and React Router. Users can browse the menu, add pizzas to their cart, create orders, and track their order status. This project demonstrates advanced routing, data loading, and form handling in React.

---

## Features

- **Menu Browsing:** View a list of pizzas with details and prices.
- **Cart Management:** Add, remove, and view pizzas in your cart.
- **Order Creation:** Fill out a form to place a new order.
- **Order Tracking:** View order details and update order status.
- **Error Handling:** Friendly error pages for failed data loads or actions.
- **Loader & Action Integration:** Uses React Router loaders and actions for data fetching and mutations.
- **Modular UI:** Clean separation of layout, features, and pages.

---

## Technologies Used

- React (functional components, hooks)
- React Router v6+ (data APIs: loaders, actions, error boundaries)
- CSS Modules or styled-components (depending on your setup)
- Vite or Create React App for development

---

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v16 or higher recommended)
- [npm](https://www.npmjs.com/)

### Installation

1. Clone this repository or download the source code.
2. Navigate to the project directory:

   ```bash
   cd 16 fast-react-pizza
   ```

3. Install dependencies:

   ```bash
   npm install
   ```

### Running the App

Start the development server:

```bash
npm start
```
or (if using Vite):

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) or [http://localhost:5173](http://localhost:5173) in your browser.

---

## Project Structure

- `src/App.jsx` – Main application and router configuration.
- `src/ui/AppLayout.jsx` – Shared layout for all pages.
- `src/ui/Home.jsx` – Home page component.
- `src/features/menu/Menu.jsx` – Pizza menu and loader.
- `src/features/cart/Cart.jsx` – Cart page and logic.
- `src/features/order/CreateOrder.jsx` – Order creation form and action.
- `src/features/order/Order.jsx` – Order details, loader, and update action.
- `src/features/order/UpdateOrder.jsx` – Order update logic.
- `src/ui/Error.jsx` – Error boundary component.

---

## Customization

- **Menu Items:** Add or edit pizzas in the menu data source.
- **Styling:** Update CSS modules or styled-components for a custom look.
- **Order Logic:** Extend order features (e.g., payment, delivery tracking).
- **Error Handling:** Customize error messages and boundaries.

---

## How It Works

- The app uses React Router's data APIs for route-based data loading (`loader`) and mutations (`action`).
- The menu, cart, and order pages are routed and rendered via a shared layout.
- Error boundaries catch and display errors for failed data loads or actions.
- The cart and order state are managed via React state or context (depending on your implementation).

---

## License

This project is for educational purposes only.

---