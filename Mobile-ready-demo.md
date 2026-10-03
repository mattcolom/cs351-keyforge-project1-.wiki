# Mobile ready demo

## Demonstrated behavior

At a wide browser size, the navigation links appear horizontally and the Home text and keyboard artwork sit side by side.

At a narrow browser size, the navigation collapses into a menu button and the Home content stacks vertically. Opening the menu displays the navigation links vertically.

## Bootstrap CSS

Bootstrap 5 CSS is imported in `src/main.jsx`. Its classes provide responsive layout:

- `container` centers content and provides responsive width limits.
- `row` groups grid columns.
- `col-12 col-sm-6 col-lg-4` makes product cards full width below 576px, half width from 576px, and one-third width from 992px.
- `col-lg-5` and `col-lg-7` divide the Home hero into two columns from 992px. Below that breakpoint, the columns stack.
- `navbar-expand-md` expands navigation horizontally from 768px. Below that breakpoint, the collapsed menu is used.
- `collapse navbar-collapse` styles the collapsible navigation area.
- `show` makes the collapsed navigation visible when the menu is open.

These breakpoints use CSS viewport width, which is not necessarily the pixel width of a screenshot.

Custom `src/App.css` supplements Bootstrap with the theme, spacing, and media queries for smaller layouts.

## JavaScript menu behavior

Bootstrap JavaScript is not imported. React controls the menu using the Navbar component's `expanded` state.

Clicking the menu button toggles that state. When expanded is true, React adds Bootstrap's `show` class to the navigation container. When false, React removes it.

The button's `aria-expanded` attribute reflects the current state. Selecting a navigation link closes the mobile menu.

Bootstrap CSS controls how the navigation looks at each breakpoint, while React handles the click interaction.

## References

- [Bootstrap grid documentation](https://getbootstrap.com/docs/5.3/layout/grid/)
- [Bootstrap navbar documentation](https://getbootstrap.com/docs/5.3/components/navbar/)

## Screenshots

The screenshots below show the wide layout, narrow layout with the menu closed, and narrow layout with the vertical menu open.

<img width="1710" height="1112" alt="Screenshot 2026-10-02 at 9 01 30 PM" src="https://github.com/user-attachments/assets/a82

<img width="489" height="916" alt="Screenshot 2026-10-02 at 9 03 38 PM" src="https://github.com/user-attachments/assets/87d8d69b-3ef6-4f0a-bfe9-dbbaf0ee06ea" />
64ed6-bfa2-42da-bca0-24b2856c29f8" />


<img width="491" height="1024" alt="Screenshot 2026-10-02 at 9 02 36 PM" src="https://github.com/user-attachments/assets/ff917a3d-89ba-4390-a5fb-29dfb1127868" />


