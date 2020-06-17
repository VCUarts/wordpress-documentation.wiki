# About the Pattern Page

The pattern page is the most common and versatile content type on the website. It is used for most content that you see on the site, though there a number of shared blocks used for the "Department" and "Degree" content types. 

There are a few nuances to keep in mind when using the Pattern Page. 

The first is that setting them as child pages to “Department” or “Degree” content types must be done manually using a WordPress plugin. This is a cumbersome process and is managed by the Communications Office. After creating any new pages, please alert the Communications Office so we can properly add them into the menu and set up the correct URL structure. See our guides on [URL structure](https://github.com/VCUarts/wordpress-documentation/wiki/URL-structure-and-guidelines) and [menu/navigation](https://github.com/VCUarts/wordpress-documentation/wiki/Website-navigation-and-sitemap-structure) for more information. 

Another nuance is that there are several available blocks to editors that have not been styled as part of the new website redesign. Those blocks should not be used.

Finally, please note that while blocks let editors customize page layout, all of the styles associated with these blocks are hard-coded. This means that changing default sizes, font colors, borders, margins, etc. for any block would globally affect the website and cannot be accomplished easily. 

Feel free to reach out to the Web Team if you have any questions or feedback regarding blocks.

**Video Tutorials**

[Watch a video demo of Pattern Pages (part 1)](https://www.youtube.com/watch?v=1mDJt5ejrTk)

[Watch a video demo of Pattern Pages (part 2)](https://www.youtube.com/watch?v=7s-YU-5yZek&feature=youtu.be)

## <a name="backtotop"></a>List of blocks available

* [Paragraph](#paragraph)
* [Image](#image)
* [Heading](#heading)
* [List](#list)
* [Quote](#quote)
* [Classic](#classic)
* [Table](#table)
* [Buttons](#buttons)
* [Separator](#separator)
* [Form](#form)
* [Embed](#embed)
* [YouTube](#youtube)
* [SoundCloud](#soundcloud)
* [Vimeo](#vimeo)
* [Accordion](#accordion)
* [Short Event List](#shorteventlist)
* [Short News List](#shortnewslist)
* [Image Carousel](#imagecarousel)
* [Media Gallery](#mediagallery)
* [Columns Component](#columnscomponent)
* [Contact Block](#contactblock)
* [Instagram Feed](#instagramfeed)
* [Twitter Feed](#twitterfeed)

## Unused blocks (please ignore)

Note: These blocks are WordPress default and have not been fully styled for our new website. Please do not use these on the website as they may display incorrectly.

* Spacer
* Columns
* Social Icons
* TikTok
* All “Reusable” Blocks

## Home Components

Note: While these blocks are technically available on Pattern Pages, they should only be used on the “Homepage” content type. There are alternative blocks that accomplish every function that these do, such as the “media gallery” or “image carousel” block which can be used instead of the “Home: Hero Space -- Carousel” block to display images in a gallery format.

* Home: Hero Space -- Carousel
* Home: Program CTA
* Home: Featured Events
* Home: Closing CTAs

## Featured Image

The featured image or the top hero image displayed on pages, is not established using a block. This can be uploaded on the “featured image” option on the right-hand side of the content editor.

![featured image](https://github.com/VCUarts/wordpress-documentation/blob/master/images/blocks/pattern-page/featured_image.png)

* Required components:
  * Format: Format: .JPG, .GIF (including animation), .PNG
  * Size: 1840 x 998 px
  * Image must include “alt text”

## Blocks in Detail

**<a name="paragraph"></a>Paragraph**

![paragraph block icon](https://github.com/VCUarts/wordpress-documentation/blob/master/images/blocks/pattern-page/paragraph_block_icon.png)

* Required components: Text
* Notes: This is a standard text block. You may change the alignment of text, bold, italicize and add hyperlinks to text. For quick access, WordPress gives the option to switch to a heading, quote or list block. If you encounter formatting issues when you copy and paste into WordPress, try cleaning the formatting of your content by first pasting it into a plaintext editor (such as TextEdit on Mac, or Notepad on PC). This shortcut wipes away any hidden formatting from your text.

![paragraph block](https://github.com/VCUarts/wordpress-documentation/blob/master/images/blocks/pattern-page/paragraph_block.png)

***

**<a name="image"></a>Image**

![image block icon](https://github.com/VCUarts/wordpress-documentation/blob/master/images/blocks/pattern-page/image_block_icon.png)

* Required components:
  * Format: Format: .JPG, .GIF (including animation), .PNG
  * Image must include “alt text”
* Optional components:
  * Caption
  * Hyperlink
* Notes: This should be used for displaying a single image.

![image block](https://github.com/VCUarts/wordpress-documentation/blob/master/images/blocks/pattern-page/image_block.png)

***

**<a name="heading"></a>Heading**

![heading block icon](https://github.com/VCUarts/wordpress-documentation/blob/master/images/blocks/pattern-page/heading_block_icon.png)

* Required components:
  * Text should be short, as this is used for headline purposes. You may also bold, italicize, and add hyperlinks to headings.
* Notes: For SEO purposes, h2 should only be used once on the page. Search engines use headings to determine content hierarchy, so an h4 should be used as a sub-heading to h3, etc.

![heading block](https://github.com/VCUarts/wordpress-documentation/blob/master/images/blocks/pattern-page/heading_block.png)

***

**<a name="list"></a>List**

![list block icon](https://github.com/VCUarts/wordpress-documentation/blob/master/images/blocks/pattern-page/list_block_icon.png)

* Text elements can be bolded, italicized, or hyperlinked.
* Lists can be ordered or unordered.
* Notes: Consider using lists on pages to break up large chunks of content to make pages read more easily.

![list block](https://github.com/VCUarts/wordpress-documentation/blob/master/images/blocks/pattern-page/list_block.png)

***

**<a name="quote"></a>Quote**

![quote block icon](https://github.com/VCUarts/wordpress-documentation/blob/master/images/blocks/pattern-page/quote_block_icon.png)

* Required components:
  * Text elements can be bolded, italicized, or hyperlinked.
* Optional components:
  * Citation
  * Notes: quote marks generated automatically when published.

![quote](https://github.com/VCUarts/wordpress-documentation/blob/master/images/blocks/pattern-page/quote_block.png)

***

**<a name="classic"></a>Classic**

![classic block icon](https://github.com/VCUarts/wordpress-documentation/blob/master/images/blocks/pattern-page/classic_block_icon.png)

* Notes: The classic block is a block-level version of the classic WordPress editor. It is not commonly used.

![classic block](https://github.com/VCUarts/wordpress-documentation/blob/master/images/blocks/pattern-page/classic_block.png)

***

**<a name="table"></a>Table**

![table block icon](https://github.com/VCUarts/wordpress-documentation/blob/master/images/blocks/pattern-page/table_block_icon.png)

* Notes: tables should never be used for website navigation or any other use that isn’t to display tabular data. At this time we are unable to import table content into the website from another file, such as a .xls or .csv file.

![table block](https://github.com/VCUarts/wordpress-documentation/blob/master/images/blocks/pattern-page/table_block.png)

***

**<a name="buttons"></a>Buttons**

![buttons block icon](https://github.com/VCUarts/wordpress-documentation/blob/master/images/blocks/pattern-page/buttons_block_icon.png)

* Required components:
  * Short text
  * Hyperlink (can be to an internal page or external page)
* Notes: Buttons can be displayed in-line or on top of each other. The button has two styles (fill) or (outline). Fill is the primary button style and should be used for “call-to-action” links that are the most important. Outline should be used for secondary “call-to-action” links. Please also note that while WordPress provides options for customizing colors in the back-end, these choices do not have an effect when published due to our custom website styles. It is best to ignore these options.

![button block](https://github.com/VCUarts/wordpress-documentation/blob/master/images/blocks/pattern-page/button_block.png)

![button styles](https://github.com/VCUarts/wordpress-documentation/blob/master/images/blocks/pattern-page/button_styles.png)

***

**<a name="separator"></a>Separator**

![separator block icon](https://github.com/VCUarts/wordpress-documentation/blob/master/images/blocks/pattern-page/separator_block_icon.png)

* Notes: The separator provides a small page break on the website, also considered a horizontal rule.

***

![separator block](https://github.com/VCUarts/wordpress-documentation/blob/master/images/blocks/pattern-page/separator_block.png)

**<a name="form"></a>Form**

![form block icon](https://github.com/VCUarts/wordpress-documentation/blob/master/images/blocks/pattern-page/form_block_icon.png)

* Notes: the form block embeds a form on a webpage that has been created separately. Due to security and privacy considerations, the Web Team manages the creation of all forms on the website. Please contact us if you would like assistance with a form.

![form block](https://github.com/VCUarts/wordpress-documentation/blob/master/images/blocks/pattern-page/form_block.png)

***

**<a name="embed"></a>Embed**

![embed block icon](https://github.com/VCUarts/wordpress-documentation/blob/master/images/blocks/pattern-page/embed_block_icon.png)

* Notes: This is a “catch-all” block that WordPress uses to embed content that is uncommon. It does not always work, depending on the embed source. We recommend contacting us if you need to use this block.

![embed block](https://github.com/VCUarts/wordpress-documentation/blob/master/images/blocks/pattern-page/embed_block.png)

***

**<a name="youtube"></a>YouTube**

![youtube block icon](https://github.com/VCUarts/wordpress-documentation/blob/master/images/blocks/pattern-page/youtube_block_icon.png)

* Notes: This embeds a single YouTube video. Videos must be public or unlisted. You may add a caption with this block.

![youtube block](https://github.com/VCUarts/wordpress-documentation/blob/master/images/blocks/pattern-page/youtube_block.png)

***

**<a name="soundcloud"></a>SoundCloud**

![soundcloud block icon](https://github.com/VCUarts/wordpress-documentation/blob/master/images/blocks/pattern-page/soundcloud_block_icon.png)

* Notes: This is used for a SoundCloud embed.

![soundcloud block](https://github.com/VCUarts/wordpress-documentation/blob/master/images/blocks/pattern-page/soundcloud_block.png)

***


**<a name="vimeo"></a>Vimeo**

![vimeo block icon](https://github.com/VCUarts/wordpress-documentation/blob/master/images/blocks/pattern-page/vimeo_block_icon.png)

* Notes: This embeds a single Vimeo video. Videos must be public or unlisted. You may add a caption with this block.

![vimeo block](https://github.com/VCUarts/wordpress-documentation/blob/master/images/blocks/pattern-page/vimeo_block.png)

***

**<a name="accordion"></a>Accordion**

![accordion block icon](https://github.com/VCUarts/wordpress-documentation/blob/master/images/blocks/pattern-page/accordion_block_icon.png)

* Required components:
  * Individual accordion choice title text
  * Individual accordion choice body text
* Optional components:
  * Main title text
  * Body text
* Notes: You can add multiple accordion sections. This is used frequently on the website for Q&A content -- featuring the question as the title and the answer as the body. If you would like to break up rows of accordions with headings, please create a new accordion block.

![accordion block](https://github.com/VCUarts/wordpress-documentation/blob/master/images/blocks/pattern-page/accordion_block.png)

***

**<a name="shorteventlist"></a>Short Event List**

![short event list icon](https://github.com/VCUarts/wordpress-documentation/blob/master/images/blocks/pattern-page/shorteventlist_block_icon.png)

* Required components:
  * Heading
  * Category (or) Organizer
  * CTA Label (This is text for the link that leads to the event type list on the calendar, often “More events”)
* Notes: this is a feed of events from either a category or an organizer on the main events calendar. Events must be added separately into the calendar to display in this feed. Please see the “[calendar and events](https://github.com/VCUarts/wordpress-documentation/wiki/Content-Type:-Events-(Calendar))” section for more information on how to add events to the calendar. This requires at least three future events to be displayed correctly.

![shorteventlist block](https://raw.githubusercontent.com/VCUarts/wordpress-documentation/master/images/blocks/pattern-page/shorteventslist_block.png?token=ABGMWDZDTU2VBDSD7E5QUMK66NW24)

***

**<a name="shortnewslist"></a>Short News List**

![shortnewslist block icon](https://github.com/VCUarts/wordpress-documentation/blob/master/images/blocks/pattern-page/shortnewslist_block_icon.png)

* Required components:
  * Heading
  * Category
  * CTA Label (This is text for the link that leads to the news category list on the website, often “Read more”)
* Notes: this is a feed of the most recent news stories associated with a single category on the website. News stories are added as separate content types. Please see the “[news](https://github.com/VCUarts/wordpress-documentation/wiki/Content-Type:-News)” documentation for more information about how to add news stories to the website. This feed requires at least three news stories to be displayed correctly.

![shortnewslist block](https://github.com/VCUarts/wordpress-documentation/blob/master/images/blocks/pattern-page/shortnewslist_block.png)

***

**<a name="imagecarousel"></a>Image Carousel**

![image carousel block icon](https://github.com/VCUarts/wordpress-documentation/blob/master/images/blocks/pattern-page/iamgecarousel_block_icon.png)

* Required components:
  * Format: Format: .JPG, .GIF (no animation), .PNG
  * Size: Any size can be displayed but we recommend landscape orientation images at a 16:9 aspect ratio
  * Image must include “alt text”
* Optional components:
  * Caption
* Notes: This can be used to display a carousel of images. This requires at least two images to function properly but we recommend having at least 3-5.

![image carousel block](https://github.com/VCUarts/wordpress-documentation/blob/master/images/blocks/pattern-page/imagecarousel_block.png)

***

**<a name="mediagallery"></a>Media Gallery**

![media gallery block icon](https://github.com/VCUarts/wordpress-documentation/blob/master/images/blocks/pattern-page/mediagallery_block_icon.png)

* Required components:
  * Images
    * Format: .JPG, .GIF (no animation), .PNG
    * Size: Any size can be displayed but we recommend landscape orientation images at a 16:9 aspect ratio
    * Image must include “alt text”
  * Video
    * This can support public and unlisted YouTube video embeds. Please note that you must enter the YouTube ID, and not the full address of the video.
    * This requires a separately uploaded thumbnail image. An easy solution is to take a screenshot of a frame from your YouTube video.
* Notes: you can display multiple videos or videos and images in this gallery. You must have four images or videos at a minimum for this to function correctly.

![media gallery block](https://github.com/VCUarts/wordpress-documentation/blob/master/images/blocks/pattern-page/mediagallery_block.png)

***

**<a name="columnscomponent"></a>Columns Component**

![columns component block icon](https://github.com/VCUarts/wordpress-documentation/blob/master/images/blocks/pattern-page/columnscomponent_block_icon.png)

* Optional components:
  * Section heading text (be brief, no more than a few words)
  * Introduction text (be brief, no more than one or two sentences)

* Two columns content
  * Required components:
    * Image
      * Format: Format: .JPG, .GIF (no animation), .PNG
      * Size: 1072 x 708 px
      * Alt text
    * Caption
    * Title
  * Optional components:
    * Hyperlinked title

![two column example](https://github.com/VCUarts/wordpress-documentation/blob/master/images/blocks/pattern-page/two_column.png)

* Three columns content
  * Required components:
    * Image
      * Format: Format: .JPG, .GIF (no animation), .PNG
      * Size: 1072 x 708 px
      * Alt text
    * Caption
    * Title
  * Optional components:
    * Hyperlinked title

    ![three column example](https://github.com/VCUarts/wordpress-documentation/blob/master/images/blocks/pattern-page/three_column_horizontal.png)

* Vertical columns content
  * Required components:
    * Image
      * Format: Format: .JPG, .GIF (no animation), .PNG
      * Size: 558 x 378 px
      * Alt text
    * Caption
    * Title
  * Optional components:
    * Hyperlinked title

![vertical column example](https://github.com/VCUarts/wordpress-documentation/blob/master/images/blocks/pattern-page/vertical_column.png)

* Notes: The “columns component” is one of the most dynamic on the website and the way it is displayed varies depending on which “columns type” is selected. Please note that the “columns component” block is a separate block from the default “columns” block, which is not styled for the website and should not be used.

![columns component](https://github.com/VCUarts/wordpress-documentation/blob/master/images/blocks/pattern-page/columns_component_block.png)

***

**<a name="contactblock"></a>Contact Block**

![contact block icon](https://github.com/VCUarts/wordpress-documentation/blob/master/images/blocks/pattern-page/contactblock_block_icon.png)

* Notes: This block can display contact information and social media links. We recommend using a “Contact Us” heading and including an email address at the minimum. Most social media platforms are included in this block -- simply type the URL for the social media account in the block editor to make the icon appear. For example, for Instagram, type in “http://www.instagram.com/vcuarts/"

![contact block](https://github.com/VCUarts/wordpress-documentation/blob/master/images/blocks/pattern-page/contactblock_block.png)

***

**<a name="instagramfeed"></a>Instagram Feed**

![instagram feed block icon](https://github.com/VCUarts/wordpress-documentation/blob/master/images/blocks/pattern-page/instagramfeed_block_icon.png)

* Notes: Displays a feed from a public Instagram account. Simply put the account name in the “User Name” field. (I.e., “vcuarts”). Paste the full link to the account in the “link” field, (I.e., http:///www.instagram.com/vcuarts/”). We recommend “Follow Us” for the corresponding text.

![instagram feed](https://github.com/VCUarts/wordpress-documentation/blob/master/images/blocks/pattern-page/instagramfeed_block.png)

***

**<a name="twitterfeed"></a>Twitter Feed**

![twitter feed block icon](https://github.com/VCUarts/wordpress-documentation/blob/master/images/blocks/pattern-page/twitterfeed_block_icon.png)

* Notes: Displays a feed from a public Twitter account. Simply put the account name in the “User Name” field. (I.e., “vcuarts”). Paste the full link to the account in the “link” field, (I.e., http:///www.twitter.com/vcuarts/”). We recommend “Follow Us” for the corresponding text.

![twitterfeed block](https://github.com/VCUarts/wordpress-documentation/blob/master/images/blocks/pattern-page/twitterfeed_block.png)

***

[Back to the top](#backtotop)
