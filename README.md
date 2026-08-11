# -Fixing-chatbot-code

# Voice Chatbot using Google Gemini API

A web page project that recognizes the user's voice, sends the text to the Gemini model, and reads the reply aloud. Built with HTML, JavaScript, and PHP, hosted on InfinityFree.

## Task: Bug Discovery and Fixing

The project contained bugs that prevented the chatbot from working (an error message "An error occurred while connecting to the server" appeared on every attempt). The following bugs were found in the original files:

### 1️- Filename blocked by hosting protection
The original filename `chat.php` repeatedly returned a **403 Forbidden** error due to InfinityFree's Anti-Bot Protection system, which sometimes blocks AJAX/fetch requests to files with certain names. The issue was resolved by renaming the file to `bot.php`.

### 2️- Wrong path in `app.js`
```js
// Before ❌ — assumes an "api" folder that doesn't actually exist
const BACKEND_URL = "api/chat.php";

// After ✅
const BACKEND_URL = "bot.php";
```

### 3️- Wrong `require` path in PHP
```php
// Before ❌
require __DIR__ . '/../config.php';

// After ✅
require __DIR__ . '/config.php';
```
Both `app.js` and `chat.php` assumed the PHP file lived inside a separate subfolder named `api`, while all the files were actually in the same folder.

### 4️- Expired Gemini model name
```php
// Before ❌ — retired
$model = 'gemini-2.0-flash';

// After ✅ — current available model
$model = 'gemini-3.6-flash';
```
The `gemini-2.0-flash` model was officially retired by Google, and `gemini-2.5-flash` became unavailable to new users, so it was updated to the latest available model.

The chatbot after fixing the bugs: https://zai.free.je/c/

### Note

The config.php file is included with an empty API key field. You must add your own Gemini API key before running the project.

Get your free API key from: https://aistudio.google.com/app/apikey
