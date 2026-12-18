# Testing and contributing to Clear Ground

## Anyone can try the demo

- Open the [practice app](https://clear-ground-philadelphia.netlify.app/). Pick the simulated McPherson Square location or another sample location in Philly.
- Try Report, Crew view and Track, including moving a report code and an update code between two browsers. On the same browser, the version with developer tools also updates Track directly.
- Test on a narrow phone and repeat with the browser enlarged. Keep location and status labels readable and the City’s 311 guidance visible.
- Report feedback using the repository’s **Practice demo feedback** form. Say what you expected, what happened and the browser you used. If your app shows **Developer tools**, open **Diagnostics** and paste the sanitized summary after checking it. Don't include exact real-world pins, report notes, passwords, tracking codes or screenshots of private records.

## The open demo's limits

Practice codes use sample data and must be passed manually between different browsers. It does not notify a crew or the City. The map is a city outline, not an address finder. The shared GPS pilot is separate and is not open for real reports. For a discarded needle in a public space, don't touch it; call Philadelphia 311.

## Working on the app is invite-only

Email [Clear Ground Philadelphia](mailto:cleargroundphilly@gmail.com?subject=Clear%20Ground) with your credentials or relevant experience and links to past work. Working source and private setup details are shared only with invited contributors, after terms are agreed. When invited, start with the private developer kit: Node.js 22.13 or newer, `npm test` for checks, `npm start` for a practice-only local server. Test with synthetic data. Do not publish a build or enable real reporting on your own.

## Blueprint style

Keep the black ground, silver wordmark and blue grid and accents. Use plain status labels as well as color. Keep controls readable at small phone sizes, leave breathing room around the instructions, and keep the practice/311 notices with the reporting flow.
