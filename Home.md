Welcome to the statico wiki!
### Install and Setup
    1. download or clone repository
    2. rename default.env to .env
    3. open .env file and update variables: "DATABASE_URL" with your DB connection string. "EMAIL_USER" and "EMAIL_PASSWORD" with you SMTP credentials "SESSION_SECRET" and "JWT_SECRET" with your secret
    4. open all .ejs files in views and static/views directories and replace "Statico" with the name of your site.
    5. in statico/controllers directory open mailController.js update 'sendVerificationMail' function with your admin Email and Email verifiction template.
    6. in terminal run: npm install
    7. in terminal run: npm run dev
    8. open localhost:3000 in you browser.
    9. Content Management: Update the site’s content using the built-in content management tools.

### Re Install
1. go to your DB admin and drop User, Role and Page collections
2. copy index.html file from /statico/setup to/ public directory
3. go to localhost:3000 and proceed with setup...

