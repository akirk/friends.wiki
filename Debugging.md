## Debugging ActivityPub

A setup that works for getting some more insight into what happens behind the scenes is the [Stream plugin](https://wordpress.org/plugins/stream/) which gives you something like a timeline of actions on the blog.

Additionally, install the [Friends Debugger](https://github.com/akirk/friends-debugger), it comes with a [Stream connector](https://github.com/akirk/friends-debugger/blob/main/class-debug-stream-connector.php) so that incoming and outgoing ActivityPub requests will appear.

As long as the [Pull Request is not merged](https://github.com/xwp/stream/pull/1462), I recommend using my slightly adapted version that can display the metadata.

![274197777-709e9082-917d-46e8-bab8-2a0e7f373c84](https://github.com/akirk/friends/assets/203408/79983d04-f4b5-402a-b221-61e7b09e8086)

Note: Since outgoing ActivityPub requests use the cron system, you need to enable "WP Cron Tracking."

<img width="806" alt="Screenshot 2024-02-08 at 09 27 58" src="https://github.com/akirk/friends/assets/203408/46bd5a10-0668-4189-b504-e5b329a149be">
