### WebRTCO

To create a WebRTCO object, you should do something like the following:

    var options;
    var webrtc = new WebRTCO(options);

For configuring and controlling the framework, you can use the following _options_:

**localVideoID** - string ID of the video tag for showing local video

Example: `options.localVideoID = "myLocalVideoObject";`

**remoteVideoID** - string ID of the video tag for showing remote video. If not defined, **getRemoteVideoID** callback function will be called every time new peer is connected (see below)

Example: `options.remoteVideoID = "myRemoteVideoObject";`

**getRemoteVideoID** - a callback function which is called by the framework when we need to get remote video tag ID from the client (used for multi-conferences)

Example:

    var id_counter = 0;
    function myRemoteVideoCalBack() {
        id_counter = id_counter + 1;
        var div = document.createElement('div');
        div.id = "video_id_" + id_counter;
    }
    options.getRemoteVideoID = myRemoteVideoCallBack;

**roomID** - string word that identifies `room` parameter in the GET request. If not set, equal to `room`

Example: `options.roomID = "chat";`

**roomName** - string that identifies room name. If not set, room name will be requested from the signaling server

Example: `options.roomName = "mynewroom";`

**pc_config** - custom peer connection configuration. If not set, default value is used

Example:

    options.pc_config = {
	    iceServers: [
	        {url: 'stun:stun1.l.google.com:19302'},
	        {url: 'stun:srun2.l.google.com:19302'},
	        {url: 'stun:stun.l.google.com:19302'}
	    ]
    };

**constraints** - custom constraints configuration. If not set, default constraints configuration is used

Example:

    options.constraints = {
        firefox: {
            audio: false,
            video: {
                mozMediaSource: 'screen',
                mediaSource: 'screen'
            }
        },
        chrome: {
            audio: false,
            video: {
            }
        }
    };

**sdp_constraints** - custom SDP constraints. If not set, default SDP constraints configuration is used

Example:

    options.sdp_constraints = {
        mandatory: {
            OfferToReceiveAudio: true,
            OfferToReceiveVideo: true
        },
        optional: []
    };

**sandbox** - _for debugging purposes_; if set, don't make calls, just get user media and stop

Example: `options.sandbox = true;`

**own_signaler** - string URL to the WebRTCO signaler installed on the customer's side. If you host your own signaling server taken from the framework (the server part written in Erlang), you can set its URL here

Example: `options.own_signaler = "http://localhost:8888/my-signaler";`

**call_back** - it is a function that will be called when we need to notify client on an event (error happened, created room etc.)

Example:

    function mycallback(msg) {
        console.log("received a callback message, code: " + msg.code + ", text: " + msg.message);
    }
    var options.call_back = mycallback;

Error codes:

        ENTERED_ROOM: 100,        // New room created, got the room URL
        NEW_PEER_CONNECTION: 101, // Created new peer connection
        UNKNOWN: 10001,           // Unknown error
        PEER_CONNECTION: 1002,    // Can't create peer connection
        MEDIA: 1003,              // Can't access user media
        SIGNALING: 1004,          // Can't reach signaling server
        ROOM_IS_FULL: 1005,       // Room is full
        REMOTE_ID: 1006,          // Remote Video ID is not defined
        DATA_CHANNEL: 1007,       // Can't create data channel
        PUBLIC_MESSAGE: 1008      // public message received from peer


**no_data_channel** - by default, data channel will be started for every peer connection. If this options is set, don't create data channel - can be useful for some problematic clients

Example: `options.no_data_channel = true;`

**hq_audio** - if set, enable high-quality audio (stereo, 44100, 256kb/s)

Example: `options.hq_audio = true;`