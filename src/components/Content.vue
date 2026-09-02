<template>
    <div class="flex flex-col">
        <div class="flex gap-1 w-full mb-3">
            <div class="youtube-logo">
                <a :href="urlVal ? `https://www.youtube.com/results?search_query=${urlVal}` : 'https://www.youtube.com'"
                    target="_blank"
                    rel="noopener noreferrer">
                    <img src="https://upload.wikimedia.org/wikipedia/commons/e/ef/Youtube_logo.png?utm_source=commons.wikimedia.org&utm_campaign=index&utm_content=original" alt="" width="64px">
                </a>
            </div>
            <div class="w-full h-full relative main-input">
                <button
                    class="absolute right-1 top-1 z-10 cursor-pointer select-none rounded bg-pink-500 px-4 py-2 text-center align-middle font-sans text-xs font-bold uppercase text-white shadow-md shadow-pink-500/20 transition-all hover:shadow-lg hover:shadow-pink-500/40 focus:opacity-[0.85] focus:shadow-none active:opacity-[0.85] active:shadow-none btn-add"
                    type="button"
                    @click="addFunction"
                >
                    ADD
                </button>

                <button
                    class="absolute right-1 top-1 z-10 cursor-pointer select-none rounded bg-pink-500 px-4 py-2 text-center align-middle font-sans text-xs font-bold uppercase text-white shadow-md shadow-pink-500/20 transition-all hover:shadow-lg hover:shadow-pink-500/40 focus:opacity-[0.85] focus:shadow-none active:opacity-[0.85] active:shadow-none hidden btn-clear"
                    type="button"
                    @click="clearUrl"
                >
                    Clear
                </button>

                <input
                    type="url"
                    class="peer h-full w-full rounded-[7px] border border-gray-200 bg-gray-100 px-3 py-2.5 pr-20 font-sans text-sm font-normal text-gray-900 outline-none"
                    placeholder="Enter YouTube URL"
                    v-model="urlVal"
                    @keyup.enter="addFunction"
                />
            </div>
        </div>

        <iframe
            v-if="srcVal"
            class="m-auto mt-3 border-4 border-gray-200 w-full"            
            height="480"
            :src="srcVal"
            title="YouTube video player"
            frameborder="0"
            allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
            allowfullscreen
        ></iframe>

        <div
            v-else
            class="mt-3 flex h-[480px] w-full items-center justify-center rounded-sm border-4 border-red-500 bg-gray-300 text-[18px] text-gray-500 sm:text-[20px] md:text-[25px]"
        >
            Enter a YouTube URL 👆
        </div>
    </div>
</template>

<script setup>
    import { ref } from 'vue';

    const urlVal = ref('');
    const srcVal = ref('');

    const addFunction = () => {
        if (!urlVal.value.trim()) {
            srcVal.value = '';
            return;
        }

        try {
            const url = new URL(urlVal.value.trim());

            let videoId = '';

            // https://www.youtube.com/watch?v=VIDEO_ID
            if (
                url.hostname === 'www.youtube.com' ||
                url.hostname === 'youtube.com'
            ) {
                videoId = url.searchParams.get('v') || '';
            }

            // https://youtu.be/VIDEO_ID
            else if (url.hostname === 'youtu.be') {
                videoId = url.pathname.substring(1);
            }

            // Invalid URL
            if (!videoId) {
                srcVal.value = '';
                return;
            }

            // Set the iframe source
            srcVal.value = `https://www.youtube.com/embed/${videoId}`;

            document.querySelector('.btn-add').style.display = 'none';
            document.querySelector('.btn-clear').style.display = 'block';

        } catch (error) {
            srcVal.value = '';
        }

    };
    const clearUrl = () => {
        if(urlVal.value){
            urlVal.value = '';
            document.querySelector('.btn-add').style.display = 'block';
            document.querySelector('.btn-clear').style.display = 'none';
        }
    }
</script>

<style>
.main-input {
    margin: auto;
}
</style>