# Shikho

A static, responsive landing-page demo for a digital learning platform. The page presents featured courses, registration and FAQ interactions, partner logos, and social links using Bootstrap components and custom CSS.

## Live Site

https://developits.github.io/Shikho/

The site is published from the root of the `main` branch through GitHub Pages.

## Status

This is a public learning project with a live GitHub Pages build. It has no published GitHub release and no application backend.

## Page Sections

- Responsive navigation with in-page anchors.
- Three-slide hero carousel.
- Six static course cards with titles and prices.
- Registration modal containing email and password fields.
- FAQ accordion covering introductory web-layout topics.
- Company-logo strip, footer, and social links.

## Built With

- Semantic HTML sections and static image assets
- Bootstrap 5.2.0 from jsDelivr
- Custom responsive CSS
- Font Awesome kit icons

## Project Structure

```text
index.html       # Complete page markup and Bootstrap components
css/style.css    # Custom layout and responsive rules
images/          # Carousel, course, company, student, and supporting assets
```

## Run Locally

```bash
git clone https://github.com/Developits/Shikho.git
cd Shikho
python3 -m http.server 8000
```

Open `http://localhost:8000`. An internet connection is required for the Bootstrap and Font Awesome CDN resources. There is no build step or package installation.

## Limitations

Course content, prices, testimonials, company claims, and registration are static presentation content. The registration form has no action or backend, so it does not create an account or persist submitted data.

## Deployment

GitHub Pages reports a successful legacy build from `main` at `/`, and the live URL returned HTTP 200 during the audit.

## License

No license file is included.
