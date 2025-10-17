# Markdown to HTML Converter

This project provides a simple, single-file web application that converts a Markdown file (`input.md`) into HTML and renders it directly in the browser. It leverages modern web technologies to deliver a responsive and clean user experience.

## Features

*   **Markdown Conversion:** Converts `input.md` to HTML using the `marked.js` library.
*   **Responsive Design:** Utilizes Tailwind CSS for a mobile-first and responsive layout.
*   **Single-File Application:** All necessary code (HTML, CSS via CDN, JS via CDN) is contained within `index.html`.

## Technologies Used

*   **HTML5:** Structure of the web page.
*   **Tailwind CSS:** Utility-first CSS framework for styling and responsiveness.
*   **JavaScript (ES6+):** For fetching the markdown file and dynamic content rendering.
*   **Marked.js:** A fast and lightweight Markdown parser and compiler written in JavaScript.

## Setup and Usage

1.  **Save Files:** Ensure `index.html`, `input.md`, and `LICENSE` are all in the same directory.
2.  **Open `index.html`:** Simply open the `index.html` file in your web browser.
3.  **View Content:** The browser will automatically fetch `input.md`, convert its content to HTML, and display it on the page.

## Project Structure

```
.
├── index.html
├── input.md
└── LICENSE
```

## License

This project is licensed under the MIT License. See the `LICENSE` file for details.
