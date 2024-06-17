## Accessibility Layer

Recharts' charts have a prop `accessibilityLayer`. This is `false` by default in 2.x, and `true` by default in 3.0 and later.

When `accessibilityLayer` is true, then Recharts adds aria labels, roles, and keyboard controls to charts.

## Recharts uses arrow keys to navigate between data points

Yes, it should use arrow keys. No, it should not use the TAB key.

If you make every element in the chart a tab stop, then a user who doesn't care about that chart has to tab through every single tab stop just to get past it. If the element is a single tab stop, then a user can just move on to the stuff they actually care about.

This practice of tabbing to a container, and arrowing between items in the container, is very common. See the WAI-ARIA authoring practices for [tabs](https://www.w3.org/WAI/ARIA/apg/patterns/tabs/), [listboxes](https://www.w3.org/WAI/ARIA/apg/patterns/listbox/), and [toolbars](https://www.w3.org/WAI/ARIA/apg/patterns/toolbar/).

## Keyboard navigation while using Screen readers

When adding accessibilityLayer to a chart component, the points become navigable with the arrow keys.

While running VoiceOver, you need to turn QuickNav off (press the left and right arrow at the same time). If the user is running VoiceOver, turns off Quick Nav, focuses on the chart, and then press the left or right arrow keys, the tooltip will move as expected. VoiceOver will also read out the contents of the tooltip.

The bad news is that the user has to know to turn QuickNav off.

Technical background
In order to support keyboard navigation, Recharts adds a keydown event listener to the chart. If you're not running a screen reader, you can tab to the chart, and press left/right arrow keys to navigate. However, by default, screen readers don't pass keypresses to keydown event listeners. The screen readers need to be in special modes for keydown listeners to work.
For the windows-based screen readers JAWS and NVDA, this means that we need "Forms Mode" to be on. For VoiceOver, this means that we need "QuickNav" to be off. By adding the role="application" attribute to the chart container, JAWS and NVDA knows to automatically pop the user into Forms Mode. This allows for a seamless user experience for JAWS/NVDA users.
However, VoiceOver doesn't support the same behavior with role="application". I haven't been able to find anything online about an alternative that VoiceOver does support. It seems like only the user can decide to exit QuickNav.

You'll need to provide documentation to your users to the effect of:

> If you're using VoiceOver on a Mac, you will need to turn QuickNav off in order to navigate our charts.

See https://github.com/recharts/recharts/discussions/4662

