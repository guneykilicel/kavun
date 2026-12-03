# kavun

A social profile web application built with **React** and **Firebase**, inspired by Instagram. It is a work in progress: authentication and profile pages are in place, and the home feed is not built yet.

**Live demo:** https://guneykilicel.github.io/kavun/

## Features

- Email and password registration and login with Firebase Authentication
- Unique usernames, checked against Cloud Firestore
- Form validation with Formik and Yup
- Protected routes
- User profile pages with posts and tagged tabs
- Toast notifications

## Tech Stack

React 18, Redux Toolkit, React Router 6, Firebase (Authentication, Cloud Firestore), Tailwind CSS, Headless UI, Formik, Yup

## Getting Started

```bash
npm install
npm start
```

To use your own Firebase project, replace the configuration in `src/firebase.js`.

## Deployment

The app is published to GitHub Pages:

```bash
npm run deploy
```
