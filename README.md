# DevBook

A developer-and-recruiter networking web app prototype. DevBook is designed to help developers build professional profiles, share posts, connect with other developers, and communicate with recruiters.

## Current features

- Developer sign-in with GitHub OAuth through Supabase
- Recruiter application submission and approval gating
- Developer profiles and member directory
- Feed interactions, including likes, saves, and reposts
- Developer follows and community messaging
- Profile reporting and moderation foundations

Some areas are still in progress. Profile and banner photo uploads, profile editing, editing your own profile from the feed, scrolling to the Save button, and more realistic profile details still need work. Some feed and chat content may be sample data.

## Built with

- HTML, CSS, and JavaScript
- Supabase for authentication and app data
- Netlify for hosting

## Run locally

1. Download or clone this repository.
2. Open `index.html` in a browser.

Some features require the Supabase project configuration and may not work when opened directly as a local file. Use the deployed Netlify site to test the hosted version.

## Deployment

The site can be deployed on Netlify. If this GitHub repository is connected to Netlify, pushing a commit will trigger a deployment. Otherwise, deploy the `index.html` file through Netlify.

## Security

Never commit a Supabase service-role key, password, or other secret to this repository. Only use the browser-safe Supabase publishable key in client-side code. Keep private credentials out of the HTML file and GitHub.

## Project status

DevBook is an actively developed prototype. Features and interface details may change as development continues.
