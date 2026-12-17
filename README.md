# Asset Abode

Asset Abode is a responsive real estate portal for browsing apartments, villas, houses, and plots. It provides featured sale and rental listings, a property search interface, service highlights, and a contact form for reaching an agent.

## Features

- Responsive navigation and mobile-friendly layout
- Property search form with location, property type, and budget fields
- Featured listings for apartments, villas, studios, and plots
- Separate sale and rental property tags
- Benefits section for buyers and tenants
- Agent enquiry form
- Smooth in-page navigation

## Technologies

- HTML5
- CSS3
- Responsive CSS Grid and Flexbox
- No external libraries or build tools required

## Project Structure

```text
.
|-- index.html
|-- style.css
|-- README.md
`-- images/
    |-- Garden plot.webp
    |-- LVR.webp
    |-- Maple court.jpg
    |-- Sunrise Villa.jpg
    |-- palm heights.webp
    `-- skyline.webp
```

## Getting Started

### Option 1: Open directly

Open `index.html` in a web browser.

### Option 2: Run with a local server

If you have Python installed:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000` in your browser.

Alternatively, use the Live Server extension in VS Code:

1. Open `index.html`.
2. Right-click the file.
3. Select **Open with Live Server**.

## Usage

- Use the property search panel to choose a location, property type, and budget.
- Browse the featured listing cards in the Properties section.
- Use the navigation links to move between Properties, Why us, and Contact.
- Complete the agent enquiry form to submit an interest request.

> The search and enquiry forms are currently front-end demonstrations. They do not send data to a backend or persist submissions.

## Customization

- Update property names, descriptions, prices, and images in `index.html`.
- Change colors, fonts, spacing, and responsive behavior in `style.css`.
- Add or replace listing images inside the `images/` directory.

## Contributing

Contributions are welcome:

1. Fork the repository.
2. Create a feature branch.
3. Make your changes.
4. Commit and push the branch.
5. Open a pull request.

## License

No license has been specified. Add a `LICENSE` file if you want to define how the project may be used and distributed.
