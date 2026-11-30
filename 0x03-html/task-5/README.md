# Task 5: Accessibility, Validation and Debugging

## Description

This task focuses on making HTML pages accessible, validating HTML documents and finding and fixing errors in broken HTML code.

## Problems Found in broken.html

1. Missing DOCTYPE declaration. Added HTML5 DOCTYPE.
2. Missing language attribute. Added lang="en".
3. Missing character encoding. Added UTF-8.
4. Missing page title. Added a title.
5. Missing viewport metadata. Added viewport.
6. Used div instead of header. Replaced it with header.
7. Incorrect heading structure. Used proper heading levels.
8. Missing main element. Added main.
9. Image had no alt attribute. Added alternative text.
10. Incorrect nesting of b and i. Replaced them with strong and em.
11. List items were not properly closed. Added closing tags.
12. Table had no headers. Added th elements.
13. Link text was not meaningful. Added descriptive text.
14. Input had no connected label. Added a label.
15. Input used the wrong type. Changed it to email.
16. Input had no id or name. Added both.
17. Used a clickable div. Replaced it with a button.
18. Used an undefined JavaScript function. Replaced it with a native form.

## Keyboard Testing

Tested the website using Tab, Shift+Tab, Enter, Space and arrow keys.

- Navigation links were tested.
- Skip links were tested.
- Form controls were tested.
- Radio buttons and checkboxes were tested.
- Submit and reset buttons were tested.

Changes made: [Write any problems you discovered and fixed.]

## Validation Results

All four website pages and fixed.html were checked using the W3C HTML Validator.

Result: [Write your actual results.]

## Lighthouse Results

| Page | Accessibility Score |
|---|---|
| index.html | [Score] |
| about.html | [Score] |
| services.html | [Score] |
| register.html | [Score] |

## Automated and Manual Testing

**Issue found by a tool:**

[Describe one actual issue reported by Lighthouse or the HTML Validator.]

**Issue that automated tools cannot fully judge:**

Whether the alternative text accurately describes the image and provides useful information to a person who cannot see it.

## No ARIA Is Better Than Bad ARIA

Native HTML elements already provide accessibility features. Adding unnecessary or incorrect ARIA attributes can confuse screen readers.

For example, aria-expanded should not be added to a button that cannot open or close anything because it would communicate a false state to users.

