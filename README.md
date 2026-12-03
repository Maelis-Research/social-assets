# social-assets

Public post images for the Maelis Research social channels.

These exist so the publishing API can fetch each image by URL. Buffer's post API accepts an
image URL only (it rejects inline data), so each file here is referenced by
`https://raw.githubusercontent.com/Maelis-Research/social-assets/main/linkedin/<file>.png`.

Images are rendered from `content/scripts/make_post_images.py` on the `content-publishing`
branch of the docs repo, using the brand palette: midnight `#1a1a2e`, cream `#faf6f0`,
ochre `#e8a838`.

Nothing else belongs in this repository.
