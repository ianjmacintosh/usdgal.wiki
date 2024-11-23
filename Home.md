Welcome to the usdgal wiki!

Common problems I solved while working on this project:
* How to get a footer to snap to the bottom of the window -- even on mobile without getting covered!
* Controlling input so users can't enter invalid values
* Scaffolding a new project with Vite, ESLint, TS, and Prettier
* Setting up a dev container
* Automatically deploying to a host (Cloudflare in my case)
* Writing tests that are actually useful and improve confidence that nothing broke

Learned:
* Dealing with numbers in different locales is trickier than expected. You can convert a Number primitive to virtually any locale you can fathom (and there's a lot) using the [`Intl.NumberFormat()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/NumberFormat/NumberFormat) constructor, but there is no native parser; so once you're displaying a number that's all gnarly, untangling it is a little tricker
  * Maybe the right approach here is to manage two copies of the number; a display version and a single "source of truth" one that's represented as a Number