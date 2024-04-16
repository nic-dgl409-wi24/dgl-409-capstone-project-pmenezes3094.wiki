for this milestone, I decided to focus on my chrome extention

instead of working on manifest2, 
I thought I'll learn to build my extention in manifest 3 so actually learning and implementing the newest technology

STEP 1.
My IDEA
1. Installable chrome abundance extension
2. First time installation requires user to enter user name and password.
3. the user name and password first time gets  verified and upon successful login the username is always saved within extension memory
4. When user right clicks on  any element on the inetrnet, the user gets option to "save to abundance" in context menu.
5. upon clicking the information the element type (image, audio, video, text, link) gets saved passed to the databsed alon withe the url of the elemnt. for that username.


STEP 2.
Gather code for my existing extension

//manifest.json

{
  "manifest_version": 2,
  "name": "Test",
  "version": "1.0",
  "permissions": ["contextMenus"],
  "background": {
    "scripts": ["background.js"],
    "persistent": false
  },
  "icons": {
    "16": "icon.png",
    "48": "icon.png",
    "128": "icon.png"
  },
  "content_scripts": [
    {
      "matches": ["<all_urls>"],
      "js": ["content.js"]
    }
  ]
}

//content.js

// // contentScript.js

// // Create a <style> element
// var styleElement = document.createElement('style');

// // Set the CSS text
// styleElement.textContent = `
//   /* Injected CSS to style context menu item */
//   #customMenuItem {
//     background-image: url('icon16.png'); /* Adjust the URL and size as needed */
//     background-repeat: no-repeat;
//     background-position: left center;
//     padding-left: 20px; /* Adjust padding as needed */
//   }
// `;

// // Append the <style> element to the <head> of the document
// document.head.appendChild(styleElement);

// // Listen for selection change events
// document.addEventListener('mouseup', function() {
//     let selectedText = window.getSelection().toString();
  
//     // Send a message to background script to update selected text
//     chrome.runtime.sendMessage({
//       action: 'updateSelectedText',
//       selectedText: selectedText
//     });
//   });

// // Listen for right-click events
// document.addEventListener('contextmenu', function(event) {
//   let mediaType = null;
//   let mediaUrl = null;

//   // Check if the right-click target is an image element
//   if (event.target.nodeName.toLowerCase() === 'img') {
//     // Extract the URL of the image
//     mediaType = 'image';
//     mediaUrl = event.target.src;
//   }
  
//   // Check if the right-click target is an audio element
//   else if (event.target.nodeName.toLowerCase() === 'audio') {
//     // Extract the URL of the audio
//     mediaType = 'audio';
//     mediaUrl = event.target.currentSrc;
//   }

//   // Check if the right-click target is a video element
//   else if (event.target.nodeName.toLowerCase() === 'video') {
//     // Extract the URL of the video
//     mediaType = 'video';
//     mediaUrl = event.target.currentSrc;
//   }

//   // Check if the right-click target is an animated GIF (identified by .gif extension)
//   else if (event.target.nodeName.toLowerCase() === 'img' && event.target.src.toLowerCase().endsWith('.gif')) {
//     // GIF is treated as video, extract its URL
//     mediaType = 'gif';
//     mediaUrl = event.target.src;
//   }

//   // If a media URL is detected, send it to the background script
//   if (mediaUrl) {
//     // Send a message to background script with the media URL and type
//     chrome.runtime.sendMessage({
//       action: 'copyMedia',
//       mediaType: mediaType,
//       mediaUrl: mediaUrl
//     });
//   }
// });


// Create a <style> element
var styleElement = document.createElement('style');

// Set the CSS text
styleElement.textContent = `
  /* Injected CSS to style context menu item */
  #customMenuItem {
    background-image: url('icon16.png'); /* Adjust the URL and size as needed */
    background-repeat: no-repeat;
    background-position: left center;
    padding-left: 20px; /* Adjust padding as needed */
  }
`;

// Append the <style> element to the <head> of the document
document.head.appendChild(styleElement);

// Listen for selection change events
document.addEventListener('mouseup', function() {
    let selectedText = window.getSelection().toString();
  
    // Send a message to background script to update selected text
    chrome.runtime.sendMessage({
      action: 'updateSelectedText',
      selectedText: selectedText
    });
});

// Listen for right-click events
document.addEventListener('contextmenu', function(event) {
  let mediaType = null;
  let mediaUrl = null;

  // Check if the right-click target is an image element
  if (event.target.nodeName.toLowerCase() === 'img') {
    // Extract the URL of the image
    mediaType = 'image';
    mediaUrl = event.target.src;
  }
  
  // Check if the right-click target is an audio element
  else if (event.target.nodeName.toLowerCase() === 'audio') {
    // Extract the URL of the audio
    mediaType = 'audio';
    mediaUrl = event.target.currentSrc;
  }

  // Check if the right-click target is a video element
  else if (event.target.nodeName.toLowerCase() === 'video') {
    // Extract the URL of the video
    mediaType = 'video';
    mediaUrl = event.target.currentSrc;
  }

  // Check if the right-click target is an animated GIF (identified by .gif extension)
  else if (event.target.nodeName.toLowerCase() === 'img' && event.target.src.toLowerCase().endsWith('.gif')) {
    // GIF is treated as image, extract its URL
    mediaType = 'gif';
    mediaUrl = event.target.src;
  }

  // If a media URL is detected, send it to the background script
  if (mediaUrl) {
    // Send a message to background script with the media URL and type
    chrome.runtime.sendMessage({
      action: 'copyMedia',
      mediaType: mediaType,
      mediaUrl: mediaUrl
    });
  }
});


//background.js

// let selectedText = '';
// let mediaUrls = {
//   image: '',
//   audio: '',
//   video: '',
//   gif: ''
// };

// chrome.runtime.onInstalled.addListener(function() {
//   chrome.contextMenus.create({
//     id: "customMenuItem",
//     title: "Save To Test",
//     contexts: ["all"]
//   });
// });

// chrome.contextMenus.onClicked.addListener(function(info, tab) {
//   if (info.menuItemId === "customMenuItem") {
//     // Check if there's selected text or media URLs
//     let contentToSave = selectedText || '';

//     // Append media URLs to the content
//     for (const [mediaType, mediaUrl] of Object.entries(mediaUrls)) {
//       if (mediaUrl) {
//         contentToSave += '\n' + mediaType + ' URL: ' + mediaUrl;
//       }
//     }

//     if (contentToSave) {
//       // Display the content in an alert
//       alert("Note saved:\n" + contentToSave);
//     } else {
//       alert("No content selected or media URL available.");
//     }

//     // Clear the media URLs for the next content capture
//     resetMediaUrls();
//   }
// });

// // Listen for messages from content scripts to update selected text or media URLs
// chrome.runtime.onMessage.addListener(function(request, sender, sendResponse) {
//   if (request.action === 'updateSelectedText') {
//     selectedText = request.selectedText;
//   } else if (request.action === 'copyMedia') {
//     // Update media URL based on media type
//     mediaUrls[request.mediaType] = request.mediaUrl;
//   }
// });

// // Function to reset media URLs to empty values
// function resetMediaUrls() {
//   for (const mediaType in mediaUrls) {
//     mediaUrls[mediaType] = '';
//   }
// }


let selectedText = '';
let mediaUrls = {
  image: '',
  audio: '',
  video: '',
  gif: ''
};

chrome.runtime.onInstalled.addListener(function() {
  chrome.contextMenus.create({
    id: "customMenuItem",
    title: "Save To Test",
    contexts: ["image", "audio", "video"]
  });
});

chrome.contextMenus.onClicked.addListener(function(info, tab) {
  if (info.menuItemId === "customMenuItem") {
    // Check if there's selected text or media URLs
    let contentToSave = selectedText || '';

    // Append media URLs to the content
    for (const [mediaType, mediaUrl] of Object.entries(mediaUrls)) {
      if (mediaUrl) {
        contentToSave += '\n' + mediaType + ' URL: ' + mediaUrl;
      }
    }

    if (contentToSave) {
      // Display the content in an alert
      alert("Note saved:\n" + contentToSave);
    } else {
      alert("No content selected or media URL available.");
    }

    // Clear the media URLs for the next content capture
    resetMediaUrls();
  }
});

// Listen for messages from content scripts to update selected text or media URLs
chrome.runtime.onMessage.addListener(function(request, sender, sendResponse) {
  if (request.action === 'updateSelectedText') {
    selectedText = request.selectedText;
  } else if (request.action === 'copyMedia') {
    // Update media URL based on media type
    mediaUrls[request.mediaType] = request.mediaUrl;
  }
});

// Function to reset media URLs to empty values
function resetMediaUrls() {
  for (const mediaType in mediaUrls) {
    mediaUrls[mediaType] = '';
  }
}


STEP 3. 
Learn about manifest 2 to manifest 3 conversion

https://developer.chrome.com/docs/extensions/develop/migrate/manifest

STEP 4.
Convert manfiest 2 to manifest 3

this is my new code post conversion

//manifest.json

{
  "manifest_version": 3,
  "name": "Test",
  "version": "1.0",
  "background": {
    "service_worker": "background.js"
  },
  "icons": {
    "16": "icon.png",
    "48": "icon.png",
    "128": "icon.png"
  },
  "content_scripts": [
    {
      "matches": ["<all_urls>"],
      "js": ["content.js"]
    }
  ],
  "permissions": [
    "contextMenus"
  ],
  "host_permissions": [
    "<all_urls>"
  ]
}

STEP 5. UPDATE SERVICE WORKER

Learn migrating to a service worker
https://developer.chrome.com/docs/extensions/develop/migrate/to-service-workers

STEP 6. MIGRATE TO A SERVICE WORKER
//manifest.json

{
  "manifest_version": 3,
  "name": "Test",
  "version": "1.0",
  "background": {
    "service_worker": "background.js"
  },
  "icons": {
    "16": "icon.png",
    "48": "icon.png",
    "128": "icon.png"
  },
  "content_scripts": [
    {
      "matches": ["<all_urls>"],
      "js": ["content.js"]
    }
  ],
  "permissions": [
    "contextMenus"
  ],
  "host_permissions": [
    "<all_urls>"
  ]
}
//background.js

let selectedText = '';
let mediaUrls = {
  image: '',
  audio: '',
  video: '',
  gif: ''
};

chrome.runtime.onInstalled.addListener(function() {
  chrome.contextMenus.create({
    id: "customMenuItem",
    title: "Save To Test",
    contexts: ["image", "audio", "video"]
  });
});

chrome.contextMenus.onClicked.addListener(function(info, tab) {
  if (info.menuItemId === "customMenuItem") {
    let contentToSave = selectedText || '';

    for (const [mediaType, mediaUrl] of Object.entries(mediaUrls)) {
      if (mediaUrl) {
        contentToSave += '\n' + mediaType + ' URL: ' + mediaUrl;
      }
    }

    if (contentToSave) {
      alert("Note saved:\n" + contentToSave);
    } else {
      alert("No content selected or media URL available.");
    }

    resetMediaUrls();
  }
});

chrome.runtime.onMessage.addListener(function(request, sender, sendResponse) {
  if (request.action === 'updateSelectedText') {
    selectedText = request.selectedText;
  } else if (request.action === 'copyMedia') {
    mediaUrls[request.mediaType] = request.mediaUrl;
  }
});

function resetMediaUrls() {
  for (const mediaType in mediaUrls) {
    mediaUrls[mediaType] = '';
  }
}
//content.js
var styleElement = document.createElement('style');
styleElement.textContent = `
  #customMenuItem {
    background-image: url('icon16.png');
    background-repeat: no-repeat;
    background-position: left center;
    padding-left: 20px;
  }
`;
document.head.appendChild(styleElement);

document.addEventListener('mouseup', function() {
  let selectedText = window.getSelection().toString();
  chrome.runtime.sendMessage({
    action: 'updateSelectedText',
    selectedText: selectedText
  });
});

document.addEventListener('contextmenu', function(event) {
  let mediaType = null;
  let mediaUrl = null;

  if (event.target.nodeName.toLowerCase() === 'img') {
    mediaType = 'image';
    mediaUrl = event.target.src;
  } else if (event.target.nodeName.toLowerCase() === 'audio') {
    mediaType = 'audio';
    mediaUrl = event.target.currentSrc;
  } else if (event.target.nodeName.toLowerCase() === 'video') {
    mediaType = 'video';
    mediaUrl = event.target.currentSrc;
  } else if (event.target.nodeName.toLowerCase() === 'img' && event.target.src.toLowerCase().endsWith('.gif')) {
    mediaType = 'gif';
    mediaUrl = event.target.src;
  }

  if (mediaUrl) {
    chrome.runtime.sendMessage({
      action: 'copyMedia',
      mediaType: mediaType,
      mediaUrl: mediaUrl
    });
  }
});

Test my code until now

Although I'm only on step 2 of this migration, I'm in the right dierction of this conversion.

As I continue on this project, the following are the steps that I have planned going foward on this chrome extension
Update API calls—Some API calls need to be replaced with more modern equivalents.
Replace blocking web request listeners—Blocking or modifying network requests in Manifest V2 could significantly degrade performance and require excessive access to sensitive user data. The Declarative Net Request API allows extensions to block or modify web content with fewer permissions and without hindering performance.
Improve extension security—Manifest V3 improves extension security in several ways. Besides an enhanced content security policy, support is removed for remotely hosted code and execution of arbitrary strings.
Publish your extension—This section describes how to perform a step-wise roll out to ensure your Manifest V3 extension works as expected by testing it with a limited audience first.
