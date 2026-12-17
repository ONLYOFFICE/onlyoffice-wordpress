# Change Log

## [Unreleased]
## Changed
- fixed editor not rendering on non-block themes 
- fixed documents created with tinymce causing a block validation error
- fixed inNewTab and showOpenButton attributes being ignored due to missing boolean casting.
- changed the JWT secret key field to a password input with a show/hide toggle
- fixed errors in the German and Spanish translations of the settings page
- added missing translations and localized date formats for German, Spanish, French, Italian, Japanese, Russian, and Chinese

## 2.3.0
## Changed
- improved security for /download and /callback api endpoitns

## 2.2.0
## Changed
- fixed xss vulnerabilities in onlyoffice-docs page component

## 2.0.0
## Added
- multisite support
- stub for onlyoffice-wordpress-block that displays error information if the document server is not accessible or the file is not found 
- settings for onlyoffice block (width, height, align, show open in onlyoffice button)
- button copy link to editor, in the table with files
- ability to insert a link to the editor on the page
- access for an anonymous user, open the document for viewing in the editor if the document is attached to a public post
- filling pdf

## Changed
- editor url
- displaying the onlyoffice-wordpress-block component in the Gutenberg editor
- remove filling for oform
- supported formats updated

## 1.1.0
## Added
- extended list of supported formats
- support docxf and oform formats
- support for the connector to work in conjunction with the plugin "Force Lowercase URLs" (https://wordpress.org/plugins/force-lowercase-urls)
- setting authorization header
- compatible with classic editor TinyMCE
- Link to docs cloud

## 1.0.2
## Changed
- fixed issues for the marketplace release

## 1.0.1
## Changed
- fixed issues for the marketplace release

## 1.0.0
## Added
- configuration page of plugin
- coediting docx, xlsx, pptx by authors
- embedded view xls, xlsx, xlsm, xlt, xltx, xltm, ods, fods, ots, csv, pps, ppsx, ppsm, ppt, pptx, pptm, pot, potx, potm, odp, fodp, otp, doc, docx, docm, dot, dotx, dotm, odt, fodt, ott, rtf, txt, html, htm, mht, xml, pdf, djvu, fb2, epub, xps, oxps on public page
- JWT support
- detecting mobile browser
- set favicon on editor page
- add goBack url for document editor