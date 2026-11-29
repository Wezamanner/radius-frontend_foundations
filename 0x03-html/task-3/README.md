# Task 3: Tables and Multimedia

## 1. HTML Table

I added a table to the `schedule.html` page to show my weekly activities.

The table contains four columns: Day, Activity, Time, and Place. It has five data rows, one for each weekday.

I used:
- `<table>` to create the table.
- `<caption>` to give the table a title.
- `<thead>` for the table headings.
- `<tbody>` for the table data.
- `<th scope="col">` for column headings.
- `<th scope="row">` for row headings.

The `scope` attribute helps screen readers understand which headings describe each cell.

## 2. Figures and Captions

I used two `<figure>` elements to display images with captions.

Each figure contains an image and a `<figcaption>` that explains the image.

A `<figure>` is better than a normal `<div>` here because it gives the image and its caption a clear meaning.

## 3. Video and Audio

I added a video and an audio player using the HTML `<video>` and `<audio>` elements.

Both players have the `controls` attribute so visitors can play, pause, and control the media.

I used the `<source>` element to specify the media file and its type.

I also added fallback text and download links for visitors whose browsers cannot play the media.

The video was downloaded from Pexels because I could not record my own video. The audio is my own recording.

**Video credit:**
- Creator: [Add the creator's name]
- Source: [Add the Pexels video page URL]

**Audio credit:**
- Source: My own recording.

## 4. Iframe

I used an `<iframe>` to display an OpenStreetMap map.

The iframe has a descriptive `title` attribute to help visitors understand its content.

I used OpenStreetMap as the source because it is a known mapping service.

## 5. Blockquote

I used `<blockquote>` to display a quotation from *Pride and Prejudice* by Jane Austen.

I used `<cite>` to identify the source of the quotation.

## 6. Code Example

I used `<pre>` and `<code>` to display an HTML code example.

The `<pre>` element preserves spaces and line breaks, while `<code>` identifies the content as computer code.

## 7. Screenshots

The screenshots below show the completed work:

- `screenshot1.png` – The table and other content.
- `screenshot-2.png` – The video, audio, iframe, and code example.
