# instamate-slides

Public, image-only host for SINAI InstaMate's daily Instagram carousels.

This repo exists solely because Meta's Instagram Content Publishing API fetches carousel
images by public HTTPS URL - it cannot accept uploaded bytes. `_engine/push_slides.py` in
the private `monis115/InstaAutomate` repo pushes each day's rendered PNGs here as
`YYYY-MM-DD/NN_name.png`, then reads them back via `raw.githubusercontent.com` to hand to
the Graph API.

Nothing else lives here on purpose: no SOP, no fee data, no captions, no logs. Safe to keep
public.
