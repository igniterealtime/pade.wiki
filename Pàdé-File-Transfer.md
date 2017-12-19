You can transfer files between Pàdé users using Candy Chat or Jitsi Meet using the Openfire httpfileupload plugin.

# Candy Chat

![](https://discourse.igniterealtime.org/uploads/default/original/2X/4/44ba39c038f89fd9ba326014e8587395ceceb5f3.png)

You can either drag and drop the files into the conversation window directly or click on the paperclip icon in the toolbar to select files. It then does the following:

* Requests for an upload/download pair of URLs (called a slot) from the Openfire httpfileupload plugin
* Does an HTTP PUT request to upload the file using the given slot
* Pastes the slot's GET url into the room conversation and converts it into a clickable link on receipt.

# Jitsi Meet

![](https://discourse.igniterealtime.org/uploads/default/optimized/2X/e/e13592947565bde8140679e10cc77c75a0cf55cf_1_327x250.png)

You can also upload/download from a video-conference using Jitsi Meet in Pàdé. Only drag and drop is supported for uploading. Drag the file and drop anywhere on the conversation panel to upload the file. When the load is uploaded, a clickable link appears in the conversation.
