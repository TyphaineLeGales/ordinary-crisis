<template>
    <div class="py-6">
        <h2 class="text-5xl  uppercase text-toxic-violet-full ">{{ post.title }}</h2>
        <ul class="flex flex-wrap mt-3"> <li v-for="tag in post.tags" class="pr-3 flex underline text-toxic-violet-full"><p>{{ tag }}</p></li></ul>
        <div class="mt-3">
            <h3 class="font-semibold">{{ post.author }}</h3>
            <p class="font-medium text-xs">{{ new Date(post.publishedAt).toLocaleDateString() }}</p>
        </div>
    </div>
    <SanityImage
        v-if="post.image?.asset?._ref"
        :asset-id="post.image.asset._ref"
        :alt="post.title"
        w="800"
        h="450"
        auto="format"
        class="w-full aspect-video object-cover"
        loading="lazy"
    />
    <PortableText :value="post.body" />
        
</template>
<script setup>
import { PortableText } from '@portabletext/vue';
const props = defineProps(['post'])
</script>