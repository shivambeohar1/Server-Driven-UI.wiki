This document covers frequently asked questions regarding our Server-Driven UI platform, from how data is embedded to how we plan to scale it for the future.

## 1. How does the backend embed data into the Figma-generated UI JSON?
The process happens in two steps to keep the design and data separate:
1. **Template Generation**: When designs are exported from Figma, our `backend-transformer` script converts the raw design JSON into a structural template. During this step, static placeholder text in Figma is replaced with dynamic template variables (e.g., `${campaign.title}`).
2. **Data Injection**: When a user opens the app, the `sdui-server` loads this template and checks the active campaign configuration (currently in `application.yaml`). It grabs the real data for that campaign, injects it into the placeholders, and serves the finalized JSON to the app.

## 2. How does this Figma to Server-Driven UI pipeline play its role in the app?
It acts as an automated bridge that completely decouples the design process from client-side engineering. Instead of Android engineers manually translating Figma designs into Kotlin code, the pipeline automatically converts design layouts into server-served JSON. 
The app's role is radically simplified: it acts as a "dumb" rendering engine that just paints whatever components are listed in the JSON. This allows new layouts to go from Figma to users' screens instantly, bypassing app store updates entirely.

## 3. How will versioning of the Server-Driven UI work?
As the app evolves, older versions of the app won't know how to render newer UI components. To solve this, versioning is handled through request headers:
- The Android app sends its current Schema Version (or App Version) in the `GET /home` request.
- The `sdui-server` compares the app's version against the components required for the current campaign.
- If the app is too old to support a new component (like a brand new `3D-Viewer`), the server will gracefully omit that component from the JSON payload or serve a compatible fallback layout, preventing the older app from crashing.

## 4. What sort of fallback mechanism will be implemented?
Network reliability is never guaranteed. If a user's device is offline or the server is temporarily unreachable, the app employs a robust fallback strategy:
- **Local Cache**: The app will attempt to load the last successfully received SDUI JSON from its local cache to keep the experience seamless.
- **Bundled Assets**: If no cache exists (e.g., first app launch on an airplane), the app falls back to a default JSON file bundled directly into the app assets (like our `app/src/main/assets/seasonal_campaign.json`). This ensures the user always sees a functional Home screen rather than an endless loading spinner.

## 5. How can this be handled with a white-labeled app where the list of apps is more than 1,000?
For a massive fleet of white-labeled apps, SDUI is a game-changer. Instead of managing 1,000 different Android codebases, you maintain a single core rendering app.
- Every tenant has a `domain-name` in its API.
- The `sdui-server` uses this `domain-name` to fetch tenant-specific data (brand colors, logos, specific component layouts) and injects it into a shared or tenant-specific template. 
- This allows you to instantly roll out UI updates, rebrand applications, or fix layouts for all 1,000+ apps simultaneously from a single backend, without triggering 1,000 separate app store releases.

## 6. What happens if a designer uses a Figma component that the Android app doesn't support yet?
If a designer introduces a totally new component in Figma, the `backend-transformer` will flag it as an unknown type. 
When the app receives the JSON, the rendering engine is designed to safely ignore any `type` it doesn't recognize. The unsupported component simply won't render, preventing the app from crashing. To get it to show up, Android engineers will need to build the corresponding Compose renderer in the app and release an update.

## 7. Does Server-Driven UI negatively affect app performance or load times?
While fetching UI from a server requires a network call, the JSON payloads are generally very lightweight and compressed. 
To ensure a snappy experience, we cache the JSON locally. When a user opens the app, we instantly render the cached UI while simultaneously making a background request to the server. If the server returns a new layout, the UI smoothly updates. This makes the perceived load time nearly zero.

## 8. Can we implement interactive features (like buttons or deep links) using this SDUI model?
Absolutely. UI components defined in the JSON can include `actions` (e.g., `{"action": "navigate_to_settings"}` or `{"action": "open_url", "url": "..."}`). 
The Android app maps these action strings to native functions. While simple interactions are easy to drive from the server, highly complex client-side interactions (like a swipeable map or a complex form with real-time local validation) are better left as native components rather than being fully server-driven.
