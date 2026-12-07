# Project 4 screenshots

Use the live GitHub Pages URL in desktop Google Chrome. Save the captures under the step labels below. The final report will use Arial and only the short answers requested by the assignment.

| Step | Capture |
| --- | --- |
| 1A | Official Network demo with `main.css` blocked and its row red |
| 1B | `data.json`, the fetch handler in `script.js`, and the loaded care tip with the github.io URL visible |
| 1C | Full Network log with Domain column, then the `data.json` Initiator source line |
| 1D | JSON Headers showing status and Content-Type; HTML response headers; HTML Timing after Empty Cache and Hard Reload; CSS Timing |
| 1E | No-throttling summary; 3G summary with filmstrip and file timings |
| 1F | Cache-Control search showing max-age; Fetch/XHR showing data.json; negative filter `-style.css` |
| 1G | Stylesheet blocked with Request conditions visible; data.json blocked with the page's error message |
| 2A | Device mode with the device toolbar visible |
| 2B | `before-mobile.html` at 320, 768, and 1024px; a framed phone in portrait and landscape |
| 2C | Updated `index.html` at 320px and the same framed phone used for 2B |
| 3A | Lighthouse score circles: Incognito, Navigation, Mobile, all categories |
| 3B | Three actual failed audits expanded |

For Part 2, use device mode's Capture screenshot command. Also capture the toolbar for 2A. Clear request blocking after 1G.

## Captured

- 1B: [data.json](screenshots/1b-json.jpg) and [JavaScript handler](screenshots/1b-javascript.jpg).
- [Loaded live page](screenshots/loaded-site.jpg): browser capture of the care tip; the address bar is outside this capture.
- Still needed for 1B: the live page after loading the care tip, with its github.io address visible.

## Short answers to complete from the captures

- 1C: Other domains and what they load, or "none."
- 1D: Serving company/CDN; DNS, connection, and SSL protocols; why CSS reused the connection.
- 1E: File that took longest on 3G.
- 2B: Biggest phone-layout problem actually observed.
- 2C: Which change made the biggest difference. The original already had a viewport tag and border-box sizing.
- 3B: Problem and proposed code fix for each of the three reported issues.

## Guides

- [Network tutorial](https://developer.chrome.com/docs/devtools/network)
- [Network demo](https://chrome.dev/devtools-network-activity/getstarted.html)
- [Device mode](https://developer.chrome.com/docs/devtools/device-mode)
- [Lighthouse](https://developer.chrome.com/docs/devtools/lighthouse)
