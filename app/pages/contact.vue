<script setup lang="ts">
const contact = {
  name: "La Nombreuse",
  addressLine1: "Rue du fort 42",
  addressLine2: "1060 Bruxelles",
  email: "lanombreuse@gmail.com",
  photoUrl: "/Nombreuse_expo_2022_2.JPG",
  mapUrl: "https://www.google.com/maps/place/La+Nombreuse/@50.8288276,4.3422884,19z/data=!3m1!4b1!4m6!3m5!1s0x47c3c52b4f439c89:0x44070cb9fabd22b2!8m2!3d50.8288276!4d4.3429321!16s%2Fg%2F11r4_tb911?entry=ttu&g_ep=EgoyMDI1MDkyMS4wIKXMDSoASAFQAw%3D%3D"
}
</script>

<template>
  <main class="wrap">
    <div class="intro">
      <h2>Présentation</h2>
      Créé en 2020 par 10 photographes, La Nombreuse n'est ni une galerie ni un espace d'exposition classique,
       mais un lieu polymorphe dédié tant à la création photographique qu'aux projets culturels, artistiques et participatifs. 
       Sa finalité ? Rendre la photographie accessible à toutes et tous en l'utilisant comme outil d'émancipation et de confiance en soi, 
       afin d'explorer avec les publics les possibilités infinies du médium photographique.
      <h2> Vision </h2> 
      Faire de la photographie un outil de lien, d'émancipation et de confiance, pour un impact positif durable sur la société.
     <h2> Missions </h2>
        <ul class="missions">
          <li>
            Diffuser et produire le travail de photographes et artistes, via des expositions,
            des conférences, des projets & des événements courts ouverts à toutes et tous.
          </li>

          <li>
            Transmettre des clés de compréhension et de lecture des images aux publics scolaires;
            aux jeunes et moins jeunes, y compris dans des contextes où la culture n'entre que
            rarement (institutions publiques de protection de la jeunesse, foyers, maisons de
            jeunes, de quartiers).
          </li>

          <li>
            Faire dialoguer la photographie avec d'autres disciplines, via des moments rencontres
            pluridisciplinaires reliant artistes et personnes issues des domaines de l'enseignement,
            de la santé, des sciences sociales, des sciences humaines, histoire, des sciences
            politiques (...).
          </li>

          <li>
            Soutenir les auteur·es de la photographie contemporaine en Fédération Wallonie Bruxelles,
            par une rémunération juste, l'accès à un atelier de post production, le partage de
            compétences et la mise en réseau.
          </li>
        </ul>
      <h2>Envie de collaborer ?</h2>

<p>
  Ouverte aux collaborations, La Nombreuse reste à l’écoute des demandes,
  des besoins et des projets à venir - qu’il s’agisse de sous-traitance,
  de commandes spécifiques ou d’initiatives culturelles à imaginer ensemble.
</p>

<a href="mailto:lanombreuse@gmail.com">
  lanombreuse@gmail.com
</a>
    <h3>Ils nous font confiance</h3>
      La Royale Union Saint-Gilloise - La Concertation - L’ISELP - Arts & Marges - Face_B - Wolubilis - Centre culturel Jacques Franck - L’Union Foundation - La commune de Saint - Gilles - La Clairière - Le Parc National Entre-Sambre-et-Meuse - La Brique - Les Festivals de Wallonie 
    </div>

    <section class="card">
      <div class="info">
        <h2 class="name">{{ contact.name }}</h2>

        <p class="row">
          <svg class="ico" viewBox="0 0 24 24" aria-hidden="true"><path d="M12 21s-7-4.35-7-10a7 7 0 1 1 14 0c0 5.65-7 10-7 10Z" fill="none" stroke="currentColor" stroke-width="1.6"/><circle cx="12" cy="11" r="2.5" fill="currentColor"/></svg>
          <span>
            <a v-if="contact.mapUrl" :href="contact.mapUrl" target="_blank" rel="noopener">
              {{ contact.addressLine1 }}<br />{{ contact.addressLine2 }}
            </a>
            <template v-else>
              {{ contact.addressLine1 }}<br />{{ contact.addressLine2 }}
            </template>
          </span>
        </p>

        <p class="row">
          <svg class="ico" viewBox="0 0 24 24" aria-hidden="true"><path d="M3 6.5 10.7 12a2 2 0 0 0 2.6 0L21 6.5M4 18h16a1 1 0 0 0 1-1V7a1 1 0 0 0-1-1H4a1 1 0 0 0-1 1v10a1 1 0 0 0 1 1Z" fill="none" stroke="currentColor" stroke-width="1.6"/></svg>
          <a :href="`mailto:${contact.email}`">{{ contact.email }}</a>
        </p>
      </div>

      <figure class="photo" v-if="contact.photoUrl">
        <img :src="contact.photoUrl" alt="Photo de l’établissement" loading="lazy" />
      </figure>
    </section>
  </main>
</template>

<style scoped>

.wrap {
  max-width: 820px;
  margin-left: 25px;
  padding: 20px 16px 80px;
}
.page-title {
  font-size: 28px;
  margin: 0 0 20px;
}
.intro {
  max-width: 660px;
  font-size: 15px;
  margin-bottom: 32px;
  color: #000000;
  line-height: 1.3;
}

.card {
  display: grid;
  grid-template-columns: 1fr;
  gap: 24px;
  border: 1px solid #eee;
  border-radius: 12px;
  padding: 20px;
  background: #fff;

}

.missions {
  list-style: none;
  padding-left: 0;
  margin: 0;
}

.missions li {
  position: relative;
  padding-left: 14px;
  margin-bottom: 4px;
}

.missions li::before {
  content: "-";
  position: absolute;
  left: 0;
}

@media (min-width: 900px) {
  .card { grid-template-columns: 1fr 1.1fr; align-items: start; }
}

.info .name {
  margin: 0 0 12px;
  font-size: 22px;
}
.row {
  display: flex;
  gap: 10px;
  align-items: flex-start;
  margin: 10px 0;
  color: #222;
}
.row a {
  color: inherit;
  text-decoration: none;
}
.row a:hover {
  text-decoration: underline;
}
.ico {
  width: 20px;
  height: 20px;
  flex: 0 0 20px;
  margin-top: 2px;
}

.photo {
  margin: 0;
}
.photo img {
  display: block;
  width: 100%;
  height: auto;
  border-radius: 10px;
}

</style>
