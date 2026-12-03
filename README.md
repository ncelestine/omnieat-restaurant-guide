# Omnieat: Toronto Restaurant Guide

A multi-page website that helps newcomers to Toronto discover some of the city's best restaurants, and gives restaurant owners a way to sign up to have their own restaurant promoted.

**Live demo:** https://ncelestine.github.io/omnieat-restaurant-guide/

![Omnieat homepage](docs/screenshots/home.png)

## Why I built it

When you move to a big city, it's hard to know where to eat unless a local points you in the right direction. I was in that position myself when I came to Toronto, so I built Omnieat as that "local guide": a short, curated list of restaurants across different cuisines, with descriptions, photos and contact details in one place.

The site also works for the restaurants. Newer or lesser-known places often get overlooked because of weak marketing, so Omnieat includes a registration form for owners who want their restaurant featured.

## Pages

| Page | What it does |
|---|---|
| **Home** | Eight featured restaurants (Indian, Japanese, steakhouse, South American, Mediterranean and more), each with a photo, a description, address, phone number and a link to its website |
| **Gallery** | A two-column CSS grid of signature dishes from each restaurant, with captions |
| **About Us** | The site's mission and the problem it solves |
| **Contact** | A feedback form (name, email, message) |
| **Register** | A membership form for restaurant owners: contact details, licence questions (radio buttons and checkboxes), date picker and a fee agreement |
| **Login** | A member sign-in form |

## Design process

I planned every page with a storyboard before writing any code, deciding the layout, fonts and element sizes up front.

| Homepage storyboard | Gallery storyboard |
|---|---|
| ![Homepage storyboard](docs/storyboard/home.png) | ![Gallery storyboard](docs/storyboard/gallery.png) |

More storyboards (About, Contact, Register, Login) are in [`docs/storyboard`](docs/storyboard).

- **Fonts:** Yeseva One for headings and body text, Sofia for the navigation bar (Google Fonts)
- **Colour palette:** warm brown background (`#a8763e`) with a deep red (`#6f1a07`) for the navigation bar, buttons, captions and footer
- **Navigation:** a fixed bar that stays at the top of the screen on every page, with a hover effect on each button

## Built with

- HTML5: semantic page structure, tables, forms with built-in validation (`required`, `type="email"`, `type="tel"`, `type="date"`), fieldsets and legends
- CSS3: an external stylesheet shared by every page, a CSS Grid layout for the gallery (adapted from a W3Schools example), hover effects and a fixed navigation bar

## Screenshots

| Restaurant listings | Dish gallery |
|---|---|
| ![Restaurant listings](docs/screenshots/home-restaurants.png) | ![Gallery](docs/screenshots/gallery.png) |

| About Us | Registration form |
|---|---|
| ![About](docs/screenshots/about.png) | ![Register](docs/screenshots/register.png) |

## Run it locally

No build step is needed. Open `index.html` in a browser, or serve the folder:

```bash
python -m http.server 8000
# then visit http://localhost:8000
```

## Notes

- This is a front-end project. The forms validate input in the browser and then show a confirmation page; there is no back end, so nothing is stored or sent anywhere.
- Restaurant details were accurate when the site was built in 2022 and may have changed since.
- Restaurant and dish photos belong to their respective restaurants and are used here only for a non-commercial portfolio project.

## What I'd improve next

- Make the layout responsive for phones and tablets (the current design uses fixed widths)
- Add a real back end for the registration, login and contact forms, with secure password handling and server-side validation
- Add search and filtering by cuisine or neighbourhood
