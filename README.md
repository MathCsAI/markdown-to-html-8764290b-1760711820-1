# Markdown to HTML Converter

This is a simple, single-page web application that demonstrates the client-side conversion of a static Markdown document into HTML. It utilizes two popular JavaScript libraries, `marked.js` for Markdown parsing and `highlight.js` for syntax highlighting of code blocks, both loaded directly from CDN.

## Features

*   **Markdown to HTML Conversion:** Converts an embedded Markdown document (`input.md`) into HTML.
*   **Syntax Highlighting:** Automatically highlights code blocks within the Markdown content using `highlight.js`.
*   **Vanilla JS, HTML, CSS:** Built without any frameworks or build tools, using pure client-side technologies.
*   **Responsive Design:** Basic CSS ensures the page is viewable across different device sizes.
*   **Loading & Error States:** Provides visual feedback during content loading and in case of processing errors.

## Live Demo

Simply open the `index.html` file in your web browser. No server is required!

## Setup and Usage

1.  **Save the Files:**
    *   Save the `index.html` content into a file named `index.html`.
    *   Save the `README.md` content into a file named `README.md`.
    *   Save the `LICENSE` content into a file named `LICENSE`.
2.  **Open in Browser:** Navigate to the directory where you saved `index.html` and open it with your preferred web browser (e.g., Chrome, Firefox, Edge).

The application will automatically:
*   Decode the embedded `input.md` data URI.
*   Use `marked.js` to convert the Markdown text into HTML.
*   Inject the resulting HTML into the `<section id="markdown-output">` element.
*   Utilize `highlight.js` to automatically detect and apply syntax highlighting to any code blocks present in the rendered Markdown.

## Project Structure

```
.
├── index.html      // The main single-page application file
├── README.md       // This documentation file
└── LICENSE         // MIT License file
```

## Technologies Used

*   **HTML5:** For the page structure.
*   **CSS3:** For styling and responsiveness.
*   **JavaScript (ES6+):** For all client-side logic.
*   **[Marked.js](https://marked.js.org/):** A Markdown parser and compiler. Loaded via CDN.
*   **[Highlight.js](https://highlightjs.org/):** A syntax highlighter for code. Loaded via CDN.

## Development Notes

*   **CDN-first Approach:** All external libraries (`marked.js`, `highlight.js`) are loaded directly from their respective CDNs using `<script src="...">` and `<link rel="stylesheet" href="...">` tags. No local installations or build steps are needed.
*   **Data URI Handling:** The `input.md` content is embedded directly within the JavaScript as a `data:text/markdown;base64,...` URI, which is then decoded using `atob()`.
*   **Integration:** `marked.js` is configured to use `highlight.js`'s `highlight` function for code blocks, ensuring seamless integration and correct language detection. `hljs.highlightAll()` is also called after rendering to catch any other potential code blocks.
*   **Error Handling:** Basic `try...catch` blocks are implemented to gracefully handle potential issues during data decoding or Markdown rendering, providing user feedback.

## License

This project is open-sourced under the MIT License. See the `LICENSE` file for more details.