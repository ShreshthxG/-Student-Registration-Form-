# student-registration-form

A student registration form with client-side validation, built with HTML, CSS and JavaScript.

## Validation rules
- Name: letters, spaces, `.`, `'` and `-`
- Email: standard format
- Mobile: 10 digits starting with 6-9 (Indian numbers)
- Course and gender: required
- Password: 8+ characters with a letter and a number; confirmation must match

## Run locally
Open `index.html` in a browser.

## Deploy on Amazon S3
1. S3 > Create bucket (unique name). Untick "Block all public access" and acknowledge.
2. Upload `index.html`, `style.css`, `script.js`.
3. Properties > Static website hosting > Enable, index document: `index.html`.
4. Permissions > Bucket policy (replace BUCKET_NAME):
```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "PublicRead",
    "Effect": "Allow",
    "Principal": "*",
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::BUCKET_NAME/*"
  }]
}
```
5. Open the bucket website endpoint.

## Connect to an EC2 backend later
1. Build an endpoint such as `POST /register` that accepts the JSON the form sends: `fullName, email, mobile, course, gender, password`.
2. Hash the password on the server (for example bcrypt). Never store it as plain text.
3. Enable CORS on the backend for your S3 website URL.
4. Serve the API over HTTPS (an S3 website endpoint is HTTP only, so put CloudFront in front of the bucket and use an HTTPS API, or the browser will block mixed content).
5. Set `API_URL` at the top of `script.js` and re-upload the file.
"# -Student-Registration-Form-" 
