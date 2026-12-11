# Capture Scope and Limitations

## What was captured

Eight administration pages were mounted in a native Edge InPrivate window and captured at 2048 × 1152 pixels. The screenshots use the supplied Vue routes, components, layouts and styling. The original Chinese UI is retained; English captions are supplied separately.

## Data source

A locally authored fixture adapter supplied synthetic responses. It did not connect to the original backend or production database.

## Checks observed

Read-oriented page loading was observed for account, merchant, order, refund, points and verification surfaces. The account editor was opened and cancelled. Points sorting and empty-code validation were observed.

## Not tested

- Original backend runtime or MySQL integration.
- JWT/MFA behavior or production authentication.
- Payment processing or payment callbacks.
- Refund execution or approval.
- Booking-rule save operations.
- Real verification transactions.
- Background workers or scheduled jobs.
- Full end-to-end regression or backend acceptance.

## Known fixture gaps

The capture adapter does not cover the optional `/api/admin/posts` endpoint. Dashboard data and permission-editor options are only partially represented by the fixture adapter. The bonus permission-editor inspection is not included in this public package.

## Language and presentation

The screenshots retain the original Chinese interface. English titles and captions are editorial aids; the application has not been translated or localized.

These boundaries are intentionally explicit so that the portfolio presents genuine frontend evidence without overstating backend or production verification.
