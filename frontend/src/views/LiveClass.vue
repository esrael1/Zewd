<template>
    <div class="h-screen flex flex-col">
        <nav class="bg-gray-900 text-white px-6 py-3 flex justify-between items-center">
            <h1 class="font-bold">Live Class</h1>
            <button @click="$router.go(-1)" class="bg-gray-700 px-3 py-1 rounded text-sm hover:bg-gray-600">Exit Class</button>
        </nav>
        <div id="jitsi-container" class="flex-1 bg-black"></div>
    </div>
</template>

<script setup>
import { onMounted, onBeforeUnmount } from 'vue';
import { useRoute } from 'vue-router';

const route = useRoute();
let api = null;

onMounted(() => {
    // Load Jitsi script
    const script = document.createElement('script');
    script.src = 'https://meet.jit.si/external_api.js';
    script.async = true;
    script.onload = initJitsi;
    document.body.appendChild(script);
});

const initJitsi = () => {
    const domain = 'meet.jit.si';
    const options = {
        roomName: route.params.meetingId,
        width: '100%',
        height: '100%',
        parentNode: document.querySelector('#jitsi-container'),
        configOverwrite: {
            startWithAudioMuted: true,
            startWithVideoMuted: true
        },
        interfaceConfigOverwrite: {
            TOOLBAR_BUTTONS: [
                'microphone', 'camera', 'closedcaptions', 'desktop', 'fullscreen',
                'fodeviceselection', 'hangup', 'profile', 'chat', 'recording',
                'livestreaming', 'etherpad', 'sharedvideo', 'settings', 'raisehand',
                'videoquality', 'filmstrip', 'invite', 'feedback', 'stats', 'shortcuts',
                'tileview', 'videobackgroundblur', 'download', 'help', 'mute-everyone',
                'e2ee'
            ],
        },
    };
    api = new window.JitsiMeetExternalAPI(domain, options);
};

onBeforeUnmount(() => {
    if (api) {
        api.dispose();
    }
});
</script>
