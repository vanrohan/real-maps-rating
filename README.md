# Maps Real Rating

It started once I realised Google Maps now publishes the "removed reviews" count. [post on X](https://x.com/vanrohan776/status/2076204575925698818)

Estimates an alternate Google Maps star rating by counting removed reviews as 1-star.

## How it's calculated

Google discloses a range of the nr of reviews it removed from a place.
Each removed review is treated as 1 star and added back in:

    adjusted = (rating * total + removed) / (total + removed)

- `rating`  Google's displayed average
- `total`   Google's review count
- `removed` disclosed upper bound of removed reviews

## Example

Google shows 4.7 from 560 reviews, up to 50 removed:

    (4.7 * 560 + 50) / (560 + 50) = 2682 / 610 = 4.4

Shown as: `Real rating 4.4 (610)`.

A novelty metric, not a verdict. Assumes every removed review was a real 1-star. Read the math before trusting it.