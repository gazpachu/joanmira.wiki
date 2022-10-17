### Design

- All designs sent for implementation need to be previously signed off. If they are not signed off, they should be pushed back.
- If you see something wrong in the designs, please contact the design team or the developer in charge of design in your team and ask them to review it before starting the implementation.
- If no designer can be allocated to a feature/change that needs to be implemented in a project, create a mockup or light version in staging. Then seek approval from the PM, design, and f/e lead.

### Mobile-first

- As a general practice, all our apps and websites should follow a mobile-first approach with Progressive Enhancement.
- Breakpoints should be defined on each app/website. The design system will not enforce any breakpoints.
- Media queries should only use min-width. If you find max-width somewhere, please refactor it.
- If mobile styles are different than tablet/desktop styles, do not put mobile styles in a media query as they should be the default styles for that selector or component.

```
.foo {
  default-thing: foo // mobile by default, keep this outside a media query
  
  // sort ascending by size
  @media(min-width: smallest) {}
  @media(min-width: next-smallest) {}
  @media(min-width: bigger) {}
  @media(min-width: biggest) {}
  
  // do not put default styles here as they will override the specific styles for larger devices
}
```

### Engineering 

- Avoid [overengineering](https://en.wikipedia.org/wiki/Overengineering#:~:text=Overengineering%20). Keep it as simple as possible without affecting safety or performance.
- Follow the [react philosophies](https://github.com/mithi/react-philosophies).
- Keep the JS bundles small. This will result in faster websites. The less JS the better. Use [code-splitting](https://web.dev/code-splitting-suspense/?utm_source=lighthouse&utm_medium=lr), [also for SSR apps](https://loadable-components.com/docs/getting-started/).
- Maximize the use of single sources of truth to keep things DRY and reusable (example: use a single icon lib, single UI components site, etc).
- Minimize the number of helpers, repositories, and tools to the strictly necessary. The less code to maintain, the better.
- Prioritize the use of well-maintained open-source packages rather than implementing a bespoke approach. Share it with the f/e team and gather support to use that OS package before adding it to a project.
- Make sure [Google Lighthouse Audit](https://web.dev/measure/) has a high score in all areas for all pages of the app.

### Animation

- Always try to use pure CSS.
- For SVG animations, it is recommended to use [svgator.com](https://www.svgator.com/).

### Internationalization

- All websites and apps should implement the supported languages.
- All websites and apps should support RTL.
- All public websites should have the locale in the URL.

### Caching

Always use CDN-cached assets with fingerprinting and cache-control public max-age=31536000.