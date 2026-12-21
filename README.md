# RefSheet

RefSheet turns character notes and reference photos into a ZIP file for an image generator. Preview the layout in your browser before you export.

## Quick start

1. Open [RefSheet](https://chicksonspeed.github.io/refsheet/).
2. Enter a character name under **Identity**.
3. Select appearance tags and add a reference photo.
4. Choose **Classic black** and one variation.
5. Select **Download zip**.

Extract the ZIP file. Open the folder named for your character and check `prompt.txt` for the details you entered.

## Features

- **Layouts.** Preview Classic black, Clean white or Story 9:16.
- **References.** Add up to four photos per character and extract a color palette.
- **Batch export.** Put multiple characters in one ZIP file.

![RefSheet identity fields and live sheet preview](docs/screenshots/refsheet.png)

## Use the prompt

For example, select **Story 9:16** for a vertical sheet. Check the preview before you download.

If you select multiple variations, look for `prompt_v1.txt` and the other numbered prompts. Paste a prompt into your image generator. Add the matching files from `photos/` as references.

If you see **Zip library failed to load**, check your connection and reload the page. RefSheet loads JSZip from a content delivery network.

## Privacy

RefSheet saves draft details in your browser. Add your photos again after you reload. Review the photos and prompt before you share an archive with another service.

[Source repository](https://github.com/chicksonspeed/refsheet)
