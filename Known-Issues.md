* videojs-record
  * The videojs-record node_modules files are currently outdated. When cloning/forking and running Coreo, the node_modules/videojs-record/dist js files need to be checked. All require('videojs') should be require('video.js') to guarantee functionality. 
  * Fix: webpack aliasing currently should prevent this from being an ongoing issue.