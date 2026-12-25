# Edu Scan Folio

[![Build and quality checks](https://github.com/raj222388/edu-scan-folio/actions/workflows/ci.yml/badge.svg)](https://github.com/raj222388/edu-scan-folio/actions/workflows/ci.yml)

A web application for managing student and teacher records with an authenticated dashboard and a separate student details page.

## Application structure

- Authenticated home dashboard
- Student and teacher listing routes
- Student detail page
- Sign-in and client-side protected routes

### Main routes

- `/` — dashboard
- `/students` — students
- `/student/:id` — student detail
- `/teachers` — teachers
- `/auth` — sign-in

## Local development

```bash
git clone https://github.com/raj222388/edu-scan-folio.git
cd edu-scan-folio
npm ci
npm run dev
```

To build the application, run `npm run build`. For lint checks, run `npm run lint`.

Configure the environment for your own authorized backend before testing connected functionality. Never commit service-role keys, private credentials, or other secrets.

> The routes listed above are documented from the source code; end-to-end runtime behavior has not been verified in this documentation update.

## Development workflow

## Project info

**URL**: https://lovable.dev/projects/d0f1cc60-4718-4c2e-8e22-b79badcc148b

## How can I edit this code?

There are several ways of editing your application.

**Use Lovable**

Simply visit the [Lovable Project](https://lovable.dev/projects/d0f1cc60-4718-4c2e-8e22-b79badcc148b) and start prompting.

Changes made via Lovable will be committed automatically to this repo.

**Use your preferred IDE**

If you want to work locally using your own IDE, you can clone this repo and push changes. Pushed changes will also be reflected in Lovable.

The only requirement is having Node.js & npm installed - [install with nvm](https://github.com/nvm-sh/nvm#installing-and-updating)

Follow these steps:

```sh
# Step 1: Clone the repository using the project's Git URL.
git clone <YOUR_GIT_URL>

# Step 2: Navigate to the project directory.
cd <YOUR_PROJECT_NAME>

# Step 3: Install the necessary dependencies.
npm i

# Step 4: Start the development server with auto-reloading and an instant preview.
npm run dev
```

**Edit a file directly in GitHub**

- Navigate to the desired file(s).
- Click the "Edit" button (pencil icon) at the top right of the file view.
- Make your changes and commit the changes.

**Use GitHub Codespaces**

- Navigate to the main page of your repository.
- Click on the "Code" button (green button) near the top right.
- Select the "Codespaces" tab.
- Click on "New codespace" to launch a new Codespace environment.
- Edit files directly within the Codespace and commit and push your changes once you're done.

## What technologies are used for this project?

This project is built with:

- Vite
- TypeScript
- React
- shadcn-ui
- Tailwind CSS

## How can I deploy this project?

Simply open [Lovable](https://lovable.dev/projects/d0f1cc60-4718-4c2e-8e22-b79badcc148b) and click on Share -> Publish.

## Can I connect a custom domain to my Lovable project?

Yes, you can!

To connect a domain, navigate to Project > Settings > Domains and click Connect Domain.

Read more here: [Setting up a custom domain](https://docs.lovable.dev/features/custom-domain#custom-domain)


## Continuous integration

GitHub Actions runs the locked dependency install, production build, and lint checks on main-branch pushes and pull requests. See the [latest check results](https://github.com/raj222388/edu-scan-folio/actions/workflows/ci.yml) for actual status. A successful build does not establish backend security or end-to-end functionality.
