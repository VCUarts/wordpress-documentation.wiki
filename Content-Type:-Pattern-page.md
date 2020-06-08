# About the Pattern Page

The pattern page is the most common and versatile content type on the website. It is used for most content that you see on the site though it can sometimes be confused for a “Department” or a “Degree” content type as there are a number of shared blocks for those content types.

There are a few nuances to keep in mind when using the Pattern Page. The first is that setting them as child pages to “Department” or “Degree” content types must be done manually using a WordPress plugin. This is a cumbersome process and is managed by the Communications Office. After creating any new pages, please alert the Communications Office so we can properly add them into the menu and set up the correct URL structure. See our guides on URL structure and the menu navigation for more information. Another nuance is that there are several available blocks to editors that have not been styled as part of the new website redesign. Those blocks should not be used.

Finally, please note that while blocks let editors customize page layout, all of the styles associated with these blocks are hard-coded. This means that changing default sizes, font colors, borders, margins, etc for any block would globally affect the website and cannot be accomplished easily. Feel free to reach out to the Web Team if you have any questions or feedback regarding blocks.

**Video Tutorials**

[Watch a video demo (part 1)](https://www.youtube.com/watch?v=1mDJt5ejrTk)
[Watch a video demo (part 2)](https://www.youtube.com/watch?v=7s-YU-5yZek&feature=youtu.be)

## List of blocks available

* [Paragraph](#paragraph)
* Image
* Heading
* List
* Quote
* Classic
* Table
* Buttons
* Separator
* Form
* Embed
* YouTube
* SoundCloud
* Vimeo
* Accordion
* Short Event List
* Short News List
* Image Carousel
* Columns Component
* Contact Block
* Instagram Feed
* Twitter Feed
* Media Gallery

## Unused blocks (please ignore)

Note: These blocks are WordPress default and have not been fully styled for our new website. Please do not use these on the website as they may display incorrectly.

* Spacer
* Columns
* Social Icons
* TikTok
* All “Reusable” Blocks

## Home Components

Note: While these blocks are technically available on Pattern Pages, they should only be used on the “Homepage” content type. There are alternative blocks that accomplish every function that these do, such as the “media gallery” or “image carousel” block which can be used instead of the “Home: Hero Space -- Carousel” block.

* Home: Hero Space -- Carousel
* Home: Program CTA
* Home: Featured Events
* Home: Closing CTAs

## Featured Image

The featured image or the top hero image displayed on pages, is not established using a block. This can be uploaded on the “featured image” option on the right-hand side of the content editor.

* Required components:
  * Format: Format: .JPG, .GIF (including animation), .PNG
  * Size: 1840 x 998px
  * Image must include “alt text”

## Blocks in Detail

**<a name="paragraph"></a>Paragraph**

![paragraph block icon](https://github.com/VCUarts/wordpress-documentation/blob/master/images/blocks/pattern-page/paragraph_block_icon.png)

* Required components: Text
* Notes: This is a standard text block. You may change the alignment of text, bold, italicize and add hyperlinks to text. For quick access, WordPress gives the option to switch to a heading, quote or list block. If you encounter formatting issues when you copy and paste into WordPress, try cleaning the formatting of your content by first pasting it into a plaintext editor (such as TextEdit on Mac, or Notepad on PC). This shortcut wipes away any hidden formatting from your text.

![paragraph block](https://github.com/VCUarts/wordpress-documentation/blob/master/images/blocks/pattern-page/paragraph-block.png)

**Image**

![image block icon](https://github.com/VCUarts/wordpress-documentation/blob/master/images/blocks/pattern-page/image_block_icon.png)

* Required components:
  * Format: Format: .JPG, .GIF (including animation), .PNG
  * Image must include “alt text”
* Optional components:
  * Caption
  * Hyperlink
* Notes: This should be used for displaying a single image.

![image block](https://github.com/VCUarts/wordpress-documentation/blob/master/images/blocks/pattern-page/image_block.png)

**Heading**

![heading block icon](https://github.com/VCUarts/wordpress-documentation/blob/master/images/blocks/pattern-page/heading_block_icon.png)

* Required components:
  * Text should be short, as this is used for headline purposes. You may also bold, italicize, and add hyperlinks to headings.
* Notes: For SEO purposes, H2 should only be used once on the page. Search engines use headings to determine content hierarchy, so an h4 should be used as a sub-heading to h3, etc.

![heading block](https://github.com/VCUarts/wordpress-documentation/blob/master/images/blocks/pattern-page/heading_block.png)

**List**

Required components:
Text elements can be bolded, italicized, or hyperlinked.
Lists can be ordered or unordered.
Notes: Consider using lists on pages to break up large chunks of content to make pages read more easily.
Quote
Required components:
Text elements can be bolded, italicized, or hyperlinked.
Optional components:
Citation
Notes: quote marks generated automatically when published.
Classic
Notes: The classic block is a moveable version of the classic WordPress editor. It is not commonly used.
Table
Notes: tables should never be used for website navigation or any other use that isn’t to display tabular data. At this time we are unable to import table content into the website from another file, such as a .xls or .csv file.
Buttons
Required components:
Short text
Hyperlink (can be to an internal page or external page)
Notes: Buttons can be displayed in-line or on top of each other. The button has two styles (fill) or (outline). Fill is the primary button style and should be used for “call-to-action” links that are the most important. Outline should be used for secondary “call-to-action” links. Please also note that while WordPress provides options for customizing colors in the back-end, these choices do not have an effect when published due to our custom website styles. It is best to ignore these options.

Separator
Notes: The separator provides a small page break on the website, also considered a horizontal rule.
Form
Notes: the form block embeds a form on a webpage that has been created separately. Due to security and privacy considerations, the Web Team manages the creation of all forms on the website. Please contact us if you would like assistance with a form.
Embed
Notes: This is a “catch-all” block that WordPress uses to embed content that is uncommon. It does not always work, depending on the embed source. We recommend contacting us if you need to use this block.
YouTube
Notes: This embeds a single YouTube video. Videos must be public or unlisted. You may add a caption with this block.
SoundCloud
Notes: This is used for a SoundCloud embed.
Vimeo
Notes: This embeds a single Vimeo video. Videos must be public or unlisted. You may add a caption with this block.
Accordion
Required components:
Individual accordion choice title text
Individual accordion choice body text
Optional components:
Main title text
Body text
Notes: You can add multiple accordion sections. This is used frequently on the website for Q&A content -- featuring the question as the title and the answer as the body. If you would like to break up rows of accordions with headings, please create a new accordion block.
Short Event List
Required components:
Heading
Category (or) Organizer
CTA Label (This is text for the link that leads to the event type list on the calendar, often “More events”)
Notes: this is a feed of events from either a category or an organizer on the main events calendar. Events must be added separately into the calendar to display in this feed. Please see the “calendar and events” section for more information on how to add events to the calendar. This requires at least three future events to be displayed correctly.
Short News List
Required components:
Heading
Category
CTA Label (This is text for the link that leads to the news category list on the website, often “Read more”)
Notes: this is a feed of the most recent news stories associated with a single category on the website. News stories are added as separate content types. Please see the “news” documentation for more information about how to add news stories to the website. This feed requires at least three future events to be displayed correctly.
Image Carousel
Required components:
Format: Format: .JPG, .GIF (no animation), .PNG
Size: Any size can be displayed but we recommend landscape orientation images at a 16:9 aspect ratio
Image must include “alt text”
Optional components:
Caption
Notes: This can be used to display a carousel of images. This requires at least two images to function properly but we recommend having at least 3-5.
Media Gallery
Required components:
Images
Format: Format: .JPG, .GIF (no animation), .PNG
Size: Any size can be displayed but we recommend landscape orientation images at a 16:9 aspect ratio
Image must include “alt text”
Video
This can support public and unlisted YouTube video embeds. Please note that you must enter the YouTube ID, and not the full address of the video.
This requires a separately uploaded thumbnail image. An easy solution is to take a screenshot of a frame from the YouTube video.
Notes: you can display multiple videos or videos and images in this gallery. You must have four images or videos at a minimum for this to function correctly.

Columns Component

Optional components:
Section heading text (be brief, no more than a few words)
Introduction text (be brief, no more than one or two sentences)


Two columns content
Required components:
Image
Format: Format: .JPG, .GIF (no animation), .PNG
Size: 1072x708px
Alt text
Caption
Title
Optional components:
Hyperlinked title

Three columns content
Required components:
Image
Format: Format: .JPG, .GIF (no animation), .PNG
Size: 1072x708px
Alt text
Caption
Title
Optional components:
Hyperlinked title

Vertical columns content
Required components:
Image
Format: Format: .JPG, .GIF (no animation), .PNG
Size: 558x378px
Alt text
Caption
Title
Optional components:
Hyperlinked title
Notes: The “columns component” is one of the most dynamic on the website and the way it is displayed varies depending on which “columns type” is selected. Please note that the “columns component” block is a separate block from the default “columns” block, which is not styled for the website and should not be used.
Contact Block

Notes: This block can display contact information and social media links. We recommend using a “Contact Us” heading and including an email address at the minimum. Most social media platforms are included in this block -- simply type the URL for the social media account in the block editor to make the icon appear. For example, for Instagram, type in “http://www.instagram.com/vcuarts/

Instagram Feed
Notes: Displays a feed from a public Instagram account. Simply put the account name in the “User Name” field. (I.e., “vcuarts”). Paste the full link to the account in the “link” field, (I.e., http:///www.instagram.com/vcuarts/”). We recommend “follow us” for the corresponding text.

Twitter Feed

Notes: Displays a feed from a public Twitter account. Simply put the account name in the “User Name” field. (I.e., “vcuarts”). Paste the full link to the account in the “link” field, (I.e., http:///www.twitter.com/vcuarts/”). We recommend “follow us” for the corresponding text.
