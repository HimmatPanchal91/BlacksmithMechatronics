BlacksmithMechatronics - fixed production build

HOW TO RUN (Windows)
1. Install Node.js if it is not already installed.
2. Extract this ZIP file.
3. Open the "build" folder.
4. Double-click START-WEBSITE.bat.
5. Open http://localhost:3000 in Chrome.

IMPORTANT
- Do not double-click index.html. Opening with file:/// causes the manifest CORS error and gives React Router a Windows file path instead of an application route.
- This package includes a small Node.js static server with SPA fallback. It serves React routes such as /products, /industries, /about and /contact correctly, including direct refreshes.
- The supplied ZIP contained only the compiled build output, not the original React source project. The fixes here correct build asset paths and provide the required local HTTP/SPA server. For source-level changes, provide the original frontend source folder.
