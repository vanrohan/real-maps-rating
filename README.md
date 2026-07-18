# Maps Real Rating

It started once I realised Google Maps is now published the "removed reviews" count. See [post on X](https://x.com/vanrohan776/status/2076204575925698818)

Estimates an alternate Google Maps star rating by counting removed reviews as 1-star.

## How it's calculated

Google discloses an upper-bound count of the reviews it removed from a place.
Each removed review is treated as 1 star and added back in:

    adjusted = (rating * total + removed) / (total + removed)

- `rating`  Google's displayed average
- `total`   Google's review count
- `removed` disclosed upper bound of removed reviews

Result is clamped to the 1-5 range.

## Example

Google shows 4.7 from 560 reviews, up to 50 removed:

    (4.7 * 560 + 50) / (560 + 50) = 2682 / 610 = 4.4

Shown as: `Real rating 4.4 (610)`.

Estimate only: Google gives an upper bound, so the result may be inaccurate.