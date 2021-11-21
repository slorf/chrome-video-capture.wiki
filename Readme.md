# Video capture Chrome extension

This Chrome extension lets you capture streams from a html video tag (if it isn't DRM protected).

## Challenges

Just wanted to dabble a bit into making a Chrome extension.
These were some of the hurdles I had to overcome:

- Communication between background, popup and page scripts: this is message based, while it could probably have been simplified if I had found out about the `chrome.extension.getBackgroundPage()` method earlier. <sup>[1] [2]</sup>
- Showing and hiding of the correct context menu: <sup>[3] [4]</sup>
  - The first idea where I logged all `video.src` strings in `targetUrlPatterns` failed, because the patterns only accepts a few schemes (for which the commonly used `blob` in streamed video is not one if them), has no regex support, nor does it provide any exclude option. <sup>[5]</sup>
  - The solution I implemented was to update the contextmenu whenever a user requests the contextmenu. By keeping a `Map` of the capturing video sources, I could message the background script with this info and instantiate an update of the context menu on the fly.
- Getting acquainted with the MediaRecorder API <sup>[8] [9]</sup>
  - For some reason I haven't figured out yet, the blob was always empty when not specifying the timeslice in the `Mediarecorder.start()` method.

## Upcoming features

- Event handlers and css pointer events on the video that prevent the context menu from showing when right clicking a video element: <sup>[6]</sup>
  - We could either remove all these settings from all video elements, but that may be a bit too intrusive and would probably disable some custom player interaction.
  - I added a popup window to the extension that reads all `video` tags and lists them up. Then we can start recording from the popup, instead of the video context menu.
- Enable/disable extension per page <sup>[7]?</sup>
- Use `import` (module support) to share the action names instead of duplicating it and keeping it in sync on both background and content scripts <sup>[10]?</sup>

[1]: https://developer.chrome.com/docs/extensions/mv3/messaging/
[2]: https://developer.chrome.com/docs/extensions/reference/extension/#method-getBackgroundPage
[3]: https://developer.chrome.com/docs/extensions/reference/contextMenus/
[4]: https://developer.chrome.com/docs/extensions/mv3/background_pages/
[5]: https://developer.chrome.com/docs/extensions/mv3/match_patterns/
[6]: https://developer.chrome.com/docs/extensions/mv3/options/
[7]: https://developer.chrome.com/docs/extensions/mv3/user_interface/
[8]: https://developers.google.com/web/updates/2016/01/mediarecorder
[9]: https://developer.mozilla.org/en-US/docs/Web/API/MediaStream_Recording_API
[10]: https://medium.com/front-end-weekly/es6-modules-in-chrome-extensions-an-introduction-313b3fce955b

