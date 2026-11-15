# weddingSite
The wedding of an alcoholic couple

## Supabase upload setup

To enable visitor uploads on the wedding-day gallery page, create a `.env` file in this folder:

```bash
VITE_SUPABASE_URL=https://edlrlzoprgmtzghxoaie.supabase.co
VITE_SUPABASE_PUBLISHABLE_KEY=your_publishable_key
```

Then create a public Storage bucket named `wedding-day-gallery` in Supabase.

Suggested storage policy setup for public event uploads:
1. Public read for the `wedding-day-gallery` bucket.
2. Insert allowed for `anon` users on `wedding-day-gallery` bucket objects.

Without these settings, the page can still be viewed but upload/refresh may fail.

## Wedding-day gallery thumbnails

The gallery can use Supabase Storage Image Transformations to serve smaller
600 x 600 thumbnails while keeping original photos for the image preview.
Existing photos do not need to be migrated. This feature is enabled by
default and requires a supported Supabase plan (Pro or above) and Image
Transformations enabled in Storage settings. To disable it, add the following
setting to the Vite environment and restart the development server or rebuild
the site:

```bash
VITE_SUPABASE_IMAGE_TRANSFORMATIONS=false
```

Transformed images are subject to Supabase usage quotas and possible charges;
check the current plan and pricing before enabling. The documented limits for
source images are 25 MB and 50 megapixels. If a thumbnail cannot be generated,
the gallery tries the original image once; if that also fails, it displays an
error. With the setting set to `false`, the gallery uses the original images.

See the [Supabase Image Transformations documentation](https://supabase.com/docs/guides/storage/serving/image-transformations)
for supported formats, limits, and current pricing.
