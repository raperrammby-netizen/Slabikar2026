const CACHE_NAME = 'slabikar-v1';
const ASSETS = [
  './',
  './index.html',
  './css/style.css',
  './js/data.js',
  './js/app.js',
  './img/maskot.svg',
  './img/vcela.svg',
  './img/sova.svg',
  './img/kocka.svg',
  './img/les.svg',
  './img/hodiny.svg'
];

self.addEventListener('install', e => {
  e.waitUntil(caches.open(CACHE_NAME).then(cache => cache.addAll(ASSETS)));
});

self.addEventListener('fetch', e => {
  e.respondWith(caches.match(e.request).then(res => res || fetch(e.request)));
});
