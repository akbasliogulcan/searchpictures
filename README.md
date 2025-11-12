Image Search App

live :https://searchpicturess.netlify.app/

A simple web application that enables users to search for images using the Unsplash API and view results with “load more” functionality.

🔍 Features

Enter a search term and retrieve matching images.

Display results in a grid/list format with image + link to original.

“Show More” button loads additional pages of results.

Responsive and minimal UI.

🛠️ Technologies

JavaScript (vanilla) for DOM manipulation and API requests

HTML & CSS for layout and styling

Unsplash API for image search (via https://api.unsplash.com/search/photos)

Hosted on Netlify (or similar static‑hosting) as a single‑page app

🚀 Getting Started
Prerequisites

An API access key from Unsplash.

A modern web browser.

Setup

Clone or download the repository.

Open index.html (or your app entry file) in your editor.

Insert your Unsplash access key at the designated location in your JS code:

const accessKey = "YOUR_ACCESS_KEY_HERE";


Launch the app (e.g., via live server, static host, or local http server).

In the UI, type a search term and press Enter to fetch images.

Click Show More to load more results.

📁 Project Structure
/ (root)
├── index.html         # Main HTML file
├── styles.css         # CSS styling
├── app.js             # Main JavaScript logic (fetch, DOM updates, pagination)
└── README.md          # This file

🧩 How it works

The form submit event triggers searchImages() function.

The function builds the Unsplash API URL with page and query parameters.

Fetches JSON response, parses data.results.

For each result, creates a wrapper div, img element, and a link element; appends into the results container.

If the page is greater than 1, the Show More button becomes visible to load next page.

Every new “Show More” click increments the page counter and fetches the next batch.

✅ Usage

Good for image‑search prototypes, UI demos, or learning fetch/DOM.

Customize styling or UI as needed.

Extend functionality: e.g., add loading indicator, error handling, filters (color/orientation), infinite scroll.

🔧 Improvements & To‑Do

Error handling: network failures, no results found.

Loading spinner while fetching.

Infinite scroll instead of “Show More” button.

Light/dark mode.

Caching or rate‑limit handling for the API.

Accessibility improvements (alt text, focus states).

📜 License

This project is open source and available under the MIT License
 (or your chosen license).
Feel free to use, modify, and share.
