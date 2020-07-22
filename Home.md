## Known accessibility issues

These are outstanding, long-term issues we are currently aware of, and are working to fix. Please also check our [Issue tracker](https://github.com/a11yproject/a11yproject.com/issues?q=is%3Aissue+is%3Aopen+label%3AAccessibility) for shorter-term issues.

## Posts and Announcements

| Severity | Issue | Reasoning |
| :-: | :--- | :--- |
| **Serious** | ARIA hidden element must not contain focusable elements | This issue is caused by how Eleventy generates reference links for heading elements. We will file bugs against their issue tracker to fix this. |


## False positives

[False positives](https://en.wikipedia.org/wiki/False_positives_and_false_negatives) are issues that are flagged by automated checkers, but the actual implementation and experiencing of using is accessible. When at all possible, test with actual people to determine if the implementation actually works as intended.

### All pages

| Severity | Issue | Reasoning |
| :-: | :--- | :--- |
| **Minor** | Links with the same name have a similar purpose | Repeated links are intentional, for cases like re-emphasizing an important call-to-action as someone navigates through the page. |

### Resources

| Severity | Issue | Reasoning |
| :-: | :--- | :--- |
| **Serious** | Insufficient color contrast | Contrast issues are being triggered as something to inspect, as the tool can't determine the contrast of an image placed using `background-image`. Images are both sufficient contrast and decorative. |
