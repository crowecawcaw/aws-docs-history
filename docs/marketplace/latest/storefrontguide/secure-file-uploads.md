

# Secure file uploads

Several places on the console accept a file. Examples are a storefront logo or banner, an end user license agreement (EULA) on an offer, or a CSV file that you import. They all work the same way. AWS Marketplace Storefront checks the file and scans it for malware before it uses the file. This page is the general reference for that behavior. Other pages describe the field. This page describes what happens to the file.

## Supported files
<a name="secure-file-uploads-upload"></a>

Each field accepts its own file types and has its own size limit. Images also have a shape: the console fits your image inside a box and refuses one it cannot fit.


| Where | File types | Largest file | Image box | 
| --- | --- | --- | --- | 
| Storefront logo | PNG, JPG | 10 MB | 400 x 300 | 
| Storefront favicon | PNG, JPG | 10 MB | 64 x 64 | 
| Storefront promotion image | PNG, JPG | 10 MB | 1920 x 1092 | 
| Storefront advertisement | PNG, JPG | 10 MB | 1920 x 290 | 
| Storefront optional advertisement | PNG, JPG | 10 MB | 640 x 360 | 
| Company logo | PNG, JPG | 10 MB | 400 x 300 | 
| Custom tile logo | PNG, JPG | 10 MB | 400 x 300 | 
| Campaign video | MP4, MOV, WebM | 5 GB | - | 
| Organization header logo | PNG, JPG | 512 KB | 1024 x 1024, each edge at least 64 px, width:height between 1:1 and 8:1 | 
| EULA on an offer or template | PDF, TXT | 10 MB for a PDF, 256 KB for a TXT | - | 
| Listings, tags and tag-category imports | CSV | 10 MB | - | 

A CSV import also has shape limits: at most 1,000 rows and 100 columns.

## After you upload a file
<a name="secure-file-uploads-happens-after-upload-file"></a>

1. You choose a file. The console checks the type and the size first, and tells you straight away if the file is too large or the wrong type. Nothing is sent yet.

1. You choose **Upload**. The console sends the file in pieces. So a large file resumes instead of restarting, and a slow connection doesn't hold the console open.

1. AWS Marketplace Storefront scans the file for malware. It also checks that the file really is the type that it claims to be.

1. If it passes, the file becomes **Ready** and the field shows it.

1. If it fails, the field tells you why, and AWS Marketplace Storefront discards the file. A file that failed never shows anywhere.

A video takes longer than an image, and nearly all of the wait is step 2 (sending the file), which depends on your connection. The checking in steps 3 and 4 is quick by comparison, and grows more slowly than the file does.

While a replacement is scanning, most fields keep showing the previous file, so your storefront never goes blank mid-upload. A EULA and a CSV import behave differently: those fields wait until the file is ready before you can continue, because there is no previous version to fall back on.

## Notifications when the check finishes
<a name="secure-file-uploads-will-told-check-finishes"></a>

Yes, for most fields. The check carries on if you navigate away, so for a storefront image or the organization logo you do not need to wait on the page.


| Where | Who is told | When | 
| --- | --- | --- | 
| Storefront images and the campaign video | The person who uploaded the file, and the organization's owners and admins | When the file goes live, when it is refused, and when it could not be checked | 
| Organization header logo | The person who uploaded the file, and the organization's owners and admins | When the file goes live, when it is refused, and when it could not be checked | 
| A EULA, and a CSV import | The person who uploaded the file | Only when it is refused, or when it could not be checked. Going live is not announced, because the form in front of you already shows it. | 

The message names the field and what it belongs to:
+ **Live:** The logo uploaded for storefront "Acme Store" is live
+ **Refused:** The EULA uploaded for account "Acme Reseller" will not be used. Upload it again.
+ **Could not be checked:** The campaign video uploaded for storefront "Acme Store" could not be processed. Upload it again.

These appear in the notifications bell on the console header, and on your organization's **Notifications** page. A refused file, or one that could not be checked, appears under **Alerts**, and a file going live appears under **Activity Log**.

## Messages you might see
<a name="secure-file-uploads-messages-may-see"></a>


| What you see | What it means | What to do | 
| --- | --- | --- | 
| This file type is not allowed. Please upload a supported file. | The file is not one of the types the field accepts | Convert it, or choose a different file | 
| This file is too large. Please upload a smaller file. | The file is larger than the field's limit | Use a smaller file. For images, export at a lower quality or smaller size | 
| This file didn't pass our security scan. Please upload a different file. | The malware scan found a threat | Do not upload the same file again. Check where it came from | 
| We could not process this file. Please try again. | The file could not be checked | Try again, or try a different file or format | 
| We're still processing your file - check back shortly. | The check has not finished yet. Your file is safe and the check continues | You don't need to upload it again. The console tells you if the file is refused or can't be checked, and for a storefront image or the organization logo, the console also tells you when it goes live | 
| A message naming your image's size in pixels and a megapixel limit | The image has too many pixels, whatever its file size | Export it at smaller dimensions | 

A CSV import has its own wording for the same outcomes. It tells you when the file isn't a valid CSV and asks you to save it as CSV UTF-8. It asks you to split a file that's over the size limit, and it tells you when a file is still being scanned.

Two things here are worth understanding, because they surprise people:
+ **A file can pass the console's first check and still be refused.** The first check reads what your computer says the file is. The real check reads the file's own contents. A PDF renamed to `.png` fails the second check, not the first.
+ **Where a field sets a smallest size or a proportion, resizing up does not help.** The console shrinks an image that is too big, but it doesn't stretch one that is too small or reshape one that is the wrong proportion, because either change visibly distorts it.

## How images are processed
<a name="secure-file-uploads-happens-image"></a>

AWS Marketplace Storefront converts an image instead of storing it as you sent it. The console fits it inside the field's box, keeping its proportions, then reduces the quality in steps until the file is small enough to load quickly. It serves most images as WebP. It serves the company logo as PNG instead, because the logo appears in email messages, and some email clients can't show WebP.

This means the file a buyer loads is not byte-for-byte the file you uploaded. It is the same image, fitted and compressed.

## File storage and access
<a name="secure-file-uploads-files-stored-see-them"></a>

It depends on whether the file is meant to be seen by buyers.
+ **Published files** – Storefront images, the campaign video, logos. AWS Marketplace Storefront serves them from a public address and caches them. Anyone with the link can load them. That's on purpose, because a buyer's browser must be able to fetch them.
+ **Private files** – end user license agreements (EULAs) and CSV imports. AWS Marketplace Storefront never publishes them. Only the feature that needs a file uses it. The offer document includes the EULA, and the import reads the CSV file.

In both cases the file belongs to your organization and to the specific thing you uploaded it for. You can't attach a file uploaded for one storefront to another storefront. No one can reach a file that belongs to another organization.

## How your files are protected
<a name="secure-file-uploads-files-protected"></a>
+ AWS Marketplace Storefront scans every file for malware before anything uses it. It refuses a file with a threat, or one that the scanner can't read. It doesn't let any file through unchecked.
+ The file's contents decide its type, not its name or what your computer says it is.
+ AWS Marketplace Storefront re-encodes images. The published image doesn't keep the details that your camera or editor added to the file.
+ Private files, such as a EULA or a CSV import, are never published and have no public address.
+ Every file belongs to your organization, so no one in another organization can reach it.

## Notes
<a name="secure-file-uploads-notes"></a>
+ The listing request form and the checkout form do not accept file attachments. Instead, the form tells the person submitting it: "The storefront admin will follow up with you." If you need files for a request, such as a EULA or a logo, contact the person who made the request to get them.
+ For most fields, a size limit you see on the console is the limit that is actually enforced. A TXT EULA is the exception. It has a much smaller limit than a PDF one, so a large TXT file can be accepted and then refused.
+ Replacing a published image does not change a copy a buyer's browser has already cached. Allow some time for the new image to appear everywhere.