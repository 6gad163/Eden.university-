# Eden University — Student Portal

A responsive static web application for the **Eden University Student Portal**, featuring student authentication, a hardcoded university logo, tuition fee status, and official examination results.

## Adding Your Logo File

The logo is hardcoded directly in `index.html` and `style.css` to load `logo.png` from the root directory on both the **Login Page** and the **Dashboard Header**:

1. Rename your Eden University logo image to `logo.png` and place it in the root folder alongside `index.html`.
2. *(Optional)* If your logo file has a different extension (such as `logo.jpg`, `logo.webp`, or `logo.svg`), update `src="logo.png"` in `index.html` to match your exact filename.

## Repository Structure

```text
├── index.html      # Main HTML markup with hardcoded logo.png references
├── style.css       # Responsive styling, logo sizing & print rules
├── script.js       # Authentication logic & session handling
├── logo.png        # <-- Place your university logo image here
├── vercel.json     # Clean routing configuration for Vercel deployment
├── .gitignore      # Standard ignore rules for OS/editor files
└── README.md       # Project documentation
```
