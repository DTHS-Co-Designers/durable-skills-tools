# Durable Skills Tools

A catalog of tools and activities designed by Design Tech High School sophomores to help teenagers practice durable skills. All projects are in early testing.

## How it works

- `index.html` is the whole site. It needs no build step.
- `projects.json` holds one entry per project. The site reads it when the page loads.

## Editing a project

Each entry in `projects.json` can have these fields. Leave a field out if there is nothing to say yet; the site shows a "coming soon" note in its place.

| Field | What it is |
| --- | --- |
| `id` | Short name used in the page address (`#id`). Don't change it once shared. |
| `name` | Project name |
| `cluster`, `skill` | Durable skill cluster and skill |
| `type` | Website, Web game, Hands-on activity, and so on |
| `modality` | Alone, Pair, Small group, Whole class, Whole school |
| `description` | One or two sentences on what it is |
| `job` | The job-to-be-done statement |
| `howTo` | What you need and the steps |
| `testing` | What early testing showed |
| `link` | Public link. Leave it out until the link works without a sign-in and shows no student names. |
| `stage` | Leave out for "Early testing", or set to "In development" |

## Privacy

Do not add student names, emails, or links that reveal them (including usernames in web addresses).
