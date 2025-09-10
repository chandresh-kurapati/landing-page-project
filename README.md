Learning Stage: Creating Your First Static Web Page

This document is about creating your first landing page, which is a very basic static webpage. Here, you will learn about two essential files in web development: index.html and style.css.
What is HTML?
HTML stands for HyperText Markup Language. It is used to structure content on the web. Using HTML, you can define headings, paragraphs, links, images, forms, and other elements for your webpage.
What is CSS?
CSS stands for Cascading Style Sheets. It is used to style the HTML content. With CSS, you can change colors, fonts, layouts, spacing, and even the look of "widgets" or boxes on the page.

index.html
<!DOCTYPE html>
<html lang="en">
<head>
 <meta charset="UTF-8">
 <meta name="viewport" content="width=device-width, initial-scale=1.0">
 <title>My First Page</title>
 <link rel="stylesheet" href="style.css">
</head>
<body>
 <header>
   <h1>Welcome to My Landing Page</h1>
 </header>

 <main>
   <p>Hello everyone!</p>
   <p>Myself Chandresh</p>
 </main>

 <footer>
   <p>© 2025 My Website</p>
 </footer>
</body>
</html>

Explanation:
    1. <!DOCTYPE html> – Declares that this file is an HTML5 document.

    2. <html lang="en"> – The root element of the page, specifying English as the language.

    3. <head> – Contains meta-information about the webpage such as title and links to CSS files.

    4. <meta charset="UTF-8"> – Ensures the page supports all characters and symbols.

    5. <meta name="viewport" content="width=device-width, initial-scale=1.0"> – Makes the page responsive on mobile devices.

    6. <title> – The text that appears on the browser tab.

    7. <link rel="stylesheet" href="style.css"> – Connects the HTML file to the CSS file for styling.

    8. <body> – Contains all visible content of the webpage.

    9. <header> – Usually contains the page heading or navigation.

    10. <main> – Contains the main content of the page.

    11. <footer> – Contains the page footer, often used for copyrights or contact info.


style.css
body {
 font-family: Arial, sans-serif;
 margin: 0;
 padding: 0;
 text-align: center;
}

header {
 background-color: #3b3da8;
 color: white;
 padding: 20px;
}

main {
 padding: 20px;
}

footer {
 background-color: #333;
 color: white;
 padding: 10px;
}

Explanation:
    1. body – Applies styles to the entire page:

        ◦ font-family sets the text font.

        ◦ margin and padding remove default spacing.

        ◦ text-align: center centers the text.

    2. header – Styles the header section:

        ◦ Sets a blue background.

        ◦ White text color.

        ◦ Adds padding around the content.

    3. main – Adds padding around the main content for better spacing.

    4. footer – Styles the footer:

        ◦ Dark background.

        ◦ White text.

        ◦ Smaller padding than the header.


Running Your Page in VSCode
    1. Install the Live Server extension by Ritwick Dey.

    2. Open your index.html file.

    3. Click “Go Live” at the bottom of VSCode.

    4. Your page will open in the browser at http://localhost:5500 (or similar).

This allows you to see changes live as you edit your HTML and CSS.
