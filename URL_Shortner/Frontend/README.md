# Frontend

This folder is for the frontend design and UI planning of the URL Shortener project.

## Scope

The frontend can provide:
- a form to submit long URLs
- optional custom alias input
- expiration date selection
- shortened URL result display
- copy-to-clipboard action
- basic analytics dashboard

## Possible Tech Choices

- HTML, CSS, JavaScript
- React
- Angular
- Vue

For this project, a simple React frontend is a practical choice if a separate UI is needed.

## Suggested Screens

- Home page for URL shortening
- Result page or result card
- URL details page
- Analytics page
- Error or invalid-link page

## Key UX Features

- clean input validation
- loading and error states
- copied-success feedback
- responsive design
- clear expired-link messaging

## API Integration

The frontend will mainly call:
- `POST /api/v1/urls`
- `GET /api/v1/urls/{shortCode}`
- `GET /api/v1/urls/{shortCode}/stats`
- `DELETE /api/v1/urls/{shortCode}`

## Notes

Keep the UI minimal for the MVP. The first version only needs a simple URL submission flow and a clean result display with the generated short link.
