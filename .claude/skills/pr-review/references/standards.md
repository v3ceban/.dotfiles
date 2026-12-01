# Standards

Rules on top of the project's own conventions, which win wherever they differ.

## Size

- No defensive code for states that can't happen. Validate at system boundaries and trust what is inside them.
- No one-caller helpers or wrappers, no separate file for something with one consumer, and no `-v2`, `new-`, or `run-` style names.
- Fix duplication, even outside the task's scope. Scope creep is welcome when it removes code.

## Comments

- None, except comments the language or tooling requires, and doc comments on public library APIs so they show up in editors. `shortcut:` comments are no exception.
- Never TODOs, change narration ("now uses X", "removed Y"), section banners, or comments that restate the code.

## Correctness

- Keep the strongest guarantees the project's language and tooling give. Never weaken them to make code compile or pass, for example with casts, ignores, or suppressions.
- One source of truth per shape or rule. Derive from it instead of redeclaring it.

## HTML and CSS

HTML describes the document's structure. CSS creates its layout and look. Every element must carry meaning: a `<ul>` and `<li>` for a list, a `<section>` for a region, a `<nav>` for navigation, a `<menu>` for a set of commands, a `<button>` for an action. Use generic containers like `<div>` and `<span>` only when no semantic element fits and the element still groups something meaningful.

- Never add an element only to style, position, group, or space its children, whether it wraps one child or several.
- A single child never needs a wrapper. Move the styles onto the child, passing a class through when it is a component:

  ```html
  <!-- Instead of -->
  <div class="bg-muted p-4"><Card /></div>

  <!-- write -->
  <Card class="bg-muted p-4" />
  ```

- Lay out siblings by styling the parent they already have with grid or flex, or make them one component whose root is the meaningful element, such as a list. Reach for pseudo-elements before adding markup for decoration.
- Use the framework's fragment where it needs a single root without an element.
- Use component APIs as designed, for example an icon prop instead of an icon child, instead of working around them.

## Output

- Scripts and CLIs print only what the user needs and ask for no confirmations that aren't needed.
