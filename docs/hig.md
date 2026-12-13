# fyyd-swift: Human interface guidance

Keep API data and authentication outside presentation. Hosts own consent, error copy, and loading or empty states.

The host owns navigation, consent and user-visible errors. Do not introduce Apple UI, target dependencies or app entitlements into this module merely to match another repository.

Reference: [Apple Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/).

Use the [platform scope](platforms.md) and [validation guide](validation.md) when changing a user-facing flow.
