# TRACE website

Public. Official marketing website for TRACE, the mobile-first public safety awareness app.

Live site: https://jamiahmcquiller.github.io/trace-website/ (once GitHub Pages is enabled on this repository)

## What this is

A marketing website only. It showcases the app, with coverage information and a waitlist. There is no public web application here, and visiting this site never launches the operational app.

- Hero: "Know what's happening around you."
- Features: nearby incidents, dispatch intelligence, instant awareness, all in the mobile app.
- Coverage explorer: area map and city or ZIP search, with coverage status from the registry in `docs/coverage.md`. No live incidents are shown.
- Waitlist: saves an email in localStorage on the device only, and says so plainly, because the waitlist backend is not connected yet. No account is created and no email is sent.
- App Store and Google Play are shown as Coming soon until the app is published.

## Identity

Graphite #20262E, Electric Lime #B7E445, Cloud White #F4F6F8, Slate Gray #687586, Signal Amber #F0A23A. Slogan: Stay aware. Stay informed.

## Related repositories

- `jamiahmcquiller/trace-mobile`: private iOS and Android app.
- `jamiahmcquiller/trace-backend`: private API, authentication, Broadcastify integration, incident processing, and notifications.
- `jamiahmcquiller/Trace`: original combined repository, kept for history and the development prototype.

## Docs

- `docs/product-direction.md`: locked Dec 10, 2026 direction, mobile-first, Citizen-inspired, website versus app, and the repository split.
- `docs/coverage.md`: regional coverage registry. Flint is the pilot, limited. Washtenaw is available. Detroit is limited. Chicago and Las Vegas have no verified provider recorded.
- `docs/broadcastify.md`: Broadcastify application submitted Dec 10, 2026, approval pending.
