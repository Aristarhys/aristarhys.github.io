---
layout: page
title: Everglow
permalink: everglow
---

Content below is aligned with [PEGI](https://pegi.info/) <span class="pegi">16</span> rating.

Leave this page immediately if you are under 16 years old.

<div class="embed embed-video">
  <iframe src="https://www.youtube.com/embed/gWVen_-URGI" title="Everglow trailer" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
</div>

<div class="embed embed-video">
  <iframe src="https://www.youtube.com/embed/2jkrECvRGrQ" title="Everglow OST" loading="lazy" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
</div>

<div class="embed embed-video">
  <iframe src="https://www.youtube.com/embed/XclZ81yFtCE" title="Everglow Lost Days OST" loading="lazy" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
</div>

<div class="embed embed-steam">
  <iframe src="https://store.steampowered.com/widget/1763150/" title="Everglow on Steam" loading="lazy" frameborder="0"></iframe>
</div>

<script>
  // The Steam widget is a fixed 646x190 canvas that does not reflow, so it is
  // scaled to the width of its box. Without JS it simply stays clipped, which
  // is how it used to look.
  (function () {
    var boxes = document.querySelectorAll('.embed-steam');
    function fit() {
      for (var i = 0; i < boxes.length; i++) {
        var box = boxes[i];
        var frame = box.firstElementChild;
        if (!frame) { continue; }
        frame.style.transform = 'scale(' + (box.clientWidth / frame.offsetWidth) + ')';
      }
    }
    window.addEventListener('resize', fit);
    fit();
  })();
</script>

<div class="embed embed-itch">
  <iframe src="https://itch.io/embed/1637622" title="Everglow on itch.io" loading="lazy" frameborder="0"><a href="https://aristarhys.itch.io/everglow">Everglow by Aristarhys</a></iframe>
</div>

<h2 id="team">Team</h2>

* Concept, story and development: Artem Bashev, Bogdan Bashev
* Artist: [Daria Zvereva](https://www.behance.net/deltadasha6787)
* Lead designer: Dora Plume
* Music: [Andrey Pryshchak](https://soundcloud.com/andrey-pryschak), Alexander Vigilante, [BLVCKVX](https://soundcloud.com/blvckvx)
* "Everglow: Lost Days" album: [Polytence](https://vk.ru/polytence)
* Motion-design, video effects: [Artur Gabdullin](https://www.youtube.com/channel/UCv-kMiohTT68NKRDefNGQFA)
* English voiceover (endings): [Sarah Collier](https://www.fiverr.com/sarahcollier714/provide-a-warm-and-engaging-english-accented-voiceover)
* Russian voiceover (endings): [Natasha Belkina](https://vk.com/natasha.belkina)
* QC: Dora Plume, Veselina Slavcheva
* Playtesters: Isamashii, Alexander Vigilante, Anton P., NikitaFallen, Karl T.
