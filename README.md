# GitHub Finder — Project Guide(Small Build#2)
<img width="2816" height="1536" alt="Gemini_Generated_Image_b3yshmb3yshmb3ys" src="https://github.com/user-attachments/assets/9949fc27-7447-4bdb-8a5c-6a8923c6ea35" />

A responsive web application that fetches and displays GitHub user profiles and their latest repositories using the GitHub Public API.

## 🚀 Features

  * **Profile Lookup:** Fetches user details including avatar, bio, location, and social links (Twitter, Blog).
  * **Repository Showcase:** Automatically fetches the user's top 6 latest repositories.
  * **Detailed Stats:** Displays follower counts, repo counts, stars, forks, and primary languages.
  * **Auto-Load:** Pre-loads a default profile on startup.
  * **Error Handling:** gracefully handles non-existent users with a UI error state.

## 🛠️ Tech Stack

  * **Frontend:** HTML5, CSS3
  * **Logic:** Vanilla JavaScript (ES6+) using `async/await` and `fetch` API.

## 📂 File Structure

  * `index.html` - The DOM structure containing `profile-container`, `repos-container`, and search inputs.
  * `style.css` - Styling for the profile cards and responsive layout.
  * `script.js` - Contains the core logic for fetching data and DOM manipulation.

## ⚙️ How It Works

The application relies on two main asynchronous functions in `script.js`:

1.  `searchUser()`: Fetches the main profile data from `https://api.github.com/users/{username}`.
2.  `fetchRepositories()`: Uses the `repos_url` returned from the first call to fetch the latest 6 repositories.

## 📝 Usage Example

The core logic uses chained asynchronous calls to build the profile. Here is the actual pattern used in the codebase:

```javascript
async function searchUser() {
  const username = searchInput.value.trim();

  try {
    // 1. Fetch User Profile
    const response = await fetch(`https://api.github.com/users/${username}`);
    if (!response.ok) throw new Error("User not found");
    
    const userData = await response.json();
    
    // 2. Render User Data
    displayUserData(userData);

    // 3. Fetch Repositories using the URL provided in the user object
    fetchRepositories(userData.repos_url);
    
  } catch (error) {
    showError();
  }
}
```

## 💻 Run Locally

1.  Clone the repository or download the files.
2.  Open `index.html` in your browser.
3.  **Default Behavior:** The app is currently configured to auto-load the profile for `Niteshagarwal01` on startup. You can change this in `script.js`:

<!-- end list -->

```javascript
// script.js (Bottom of file)
searchInput.value = "YourUsername"; // Change default user here
searchUser();
```

## 🔧 Customization

  * **Repository Limit:** To change the number of repos displayed, modify the `per_page` parameter in `fetchRepositories`:
    ```javascript
    const response = await fetch(reposUrl + "?per_page=6"); // Change 6 to your desired number
    ```
  * **Date Formatting:** The app uses `toLocaleDateString("en-US")`. You can modify the `formatDate` function to change how dates appear on repo cards.

## ⚠️ API Limits

This app uses the unauthenticated GitHub API, which is limited to **60 requests per hour**. If you see no results or errors in the console (`403 Forbidden`), you have likely hit this limit.

-----

*Contributions welcome — feel free to open issues or create PRs to add features or fixes.*


