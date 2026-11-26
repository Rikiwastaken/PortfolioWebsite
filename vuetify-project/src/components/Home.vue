<script setup>
const cvUrl = `${import.meta.env.BASE_URL}CV.pdf`
</script>

<template>
    <main class="home-page">
        <v-container class="page-content py-8 py-md-12">
            <section class="intro-layout">
                <div class="intro-copy">
                    <p class="kicker">ARNAUD KRAFFT <span>—</span> GAME DEVELOPER<span>—</span> ENGINEER</p>

                    <nav class="intro-links" aria-label="Portfolio links">
                        <RouterLink to="/skypiercer" class="text-link">
                            Explore my work <v-icon icon="mdi-arrow-down-right" size="18" />
                        </RouterLink>
                        <a class="text-link" href="https://github.com/Rikiwastaken" target="_blank"
                            rel="noopener noreferrer">
                            GitHub <v-icon icon="mdi-arrow-up-right" size="16" />
                        </a>
                        <a class="text-link" href="https://rikiwastaken.itch.io" target="_blank"
                            rel="noopener noreferrer">
                            Itch.io <v-icon icon="mdi-arrow-up-right" size="16" />
                        </a>
                        <a class="text-link" :href="cvUrl" target="_blank" rel="noopener noreferrer">
                            CV <v-icon icon="mdi-arrow-up-right" size="16" />
                        </a>

                    </nav>
                </div>


            </section>

            <section class="work-section" aria-labelledby="work-heading">
                <header class="section-heading">
                    <div>
                        <h2 id="work-heading">What I am working on</h2>
                    </div>
                </header>

                <RouterLink to="/skypiercer" class="feature-link" aria-label="Explore Skypiercer">
                    <div class="feature-image-wrap">
                        <v-img
                            src="https://raw.githubusercontent.com/Rikiwastaken/SkypiercerFE/main/ReadmeImages/Title.png"
                            alt="Skypiercer title screen" class="feature-image" cover>
                            <template #placeholder>
                                <div class="image-placeholder">SKYPIERCER</div>
                            </template>
                        </v-img>
                    </div>
                    <div class="feature-caption">
                        <div>
                            <p class="card-kicker">MAIN PROJECT</p>
                            <h2>Skypiercer</h2>
                        </div>
                        <p>A tactical RPG inspired by Fire Emblem.</p>
                        <v-icon icon="mdi-arrow-up-right" size="20" />
                    </div>
                </RouterLink>

                <RouterLink to="/itch" class="work-row">
                    <div class="work-image game-image">
                        <v-img src="/images/games/GyroCore.png" alt="GyroCore game artwork" cover />
                    </div>
                    <div class="work-copy">
                        <p class="card-kicker">GAMES · GAME JAMS</p>
                        <h3>Small games made with others for Jame Jams</h3>
                        <p>
                            Horror, speedrun puzzles, action... There are the games I made for Game Jams and some
                            personnal projects and
                            prototypes.
                        </p>
                    </div>
                    <span class="row-link">Browse the games <v-icon icon="mdi-arrow-up-right" size="17" /></span>
                </RouterLink>

                <RouterLink to="/research" class="work-row">
                    <div class="work-image research-image">
                        <v-img src="/images/games/PTVR.png" alt="PTVR virtual reality scene" contain />
                    </div>
                    <div class="work-copy">
                        <p class="card-kicker">RESEARCH · VIRTUAL REALITY</p>
                        <h3>Research projects made during internships</h3>
                        <p>
                            Research projects include PTVR, a tool for turning testimony into navigable VR scenes,
                            and VRSketcher2, a collaborative sketching study.
                        </p>
                    </div>
                    <span class="row-link">See the research <v-icon icon="mdi-arrow-up-right" size="17" /></span>
                </RouterLink>
            </section>

            <footer class="home-footer">
                <p>All of what I worked on is on my github.</p>
                <div>
                    <a href="https://github.com/Rikiwastaken" target="_blank" rel="noopener noreferrer">
                        GitHub <v-icon icon="mdi-arrow-up-right" size="16" />
                    </a>
                    <a href="https://rikiwastaken.itch.io" target="_blank" rel="noopener noreferrer">
                        Itch.io <v-icon icon="mdi-arrow-up-right" size="16" />
                    </a>
                </div>
            </footer>
        </v-container>
    </main>
</template>

<style scoped>
.home-page {
    min-height: 100vh;
    color: #242621;
    background: #e9e7df;
}

.page-content {
    max-width: 1080px;
}

.intro-layout {
    display: grid;
    align-items: center;

    gap: clamp(2.5rem, 7vw, 6rem);
    padding: 1.5rem 0 5.5rem;
}

.kicker,
.card-kicker {
    color: #ae4f35;
    font-size: 2rem;
    font-weight: 700;
}

.kicker {
    margin-bottom: 1.25rem;
}

.kicker span {
    padding: 0 0.35rem;
    color: #99968b;
}

h1,
h2,
h3,
p {
    margin-top: 0;
}

h1 {
    margin-bottom: 1.5rem;
    font-size: clamp(3.2rem, 7.5vw, 6.3rem);
    font-weight: 700;
    letter-spacing: -0.075em;
    line-height: 0.91;
}

h1 em {
    color: #ae4f35;
    font-family: Georgia, 'Times New Roman', serif;
    font-weight: 400;
    letter-spacing: -0.08em;
}

.intro {
    max-width: 26rem;
    margin-bottom: 1.8rem;
    color: #66675f;
    font-size: 1.05rem;
    line-height: 1.7;
}

.intro-links {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 1.2rem 1.6rem;
}

.text-link,
.row-link,
.home-footer a {
    color: #242621;
    font-size: 0.88rem;
    font-weight: 600;
    text-decoration: none;
}

.text-link:first-child {
    color: #ae4f35;
}

.text-link .v-icon,
.row-link .v-icon,
.home-footer .v-icon {
    vertical-align: middle;
}

.text-link:hover,
.row-link:hover,
.home-footer a:hover {
    color: #ae4f35;
}

.feature-link {
    display: block;
    color: inherit;
    text-decoration: none;
}

.feature-image-wrap {
    position: relative;
    border: 1px solid #c5c3ba;
    background: #d3d0c7;
}

.feature-image {
    height: clamp(260px, 37vw, 430px);
}

.image-placeholder {
    display: grid;
    height: 100%;
    place-items: center;
    color: #66675f;
    font-size: 1.25rem;
    font-weight: 700;
    letter-spacing: 0.12em;
}

.image-index {
    position: absolute;
    right: 0.75rem;
    bottom: 0.75rem;
    padding: 0.45rem 0.6rem;
    color: #f2f0e9;
    background: #242621;
    font-size: 0.65rem;
    font-weight: 700;
    letter-spacing: 0.1em;
}

.feature-caption {
    display: grid;
    align-items: center;
    grid-template-columns: 1fr 1.2fr auto;
    gap: 1rem;
    padding: 1rem 0;
    border-bottom: 1px solid #c5c3ba;
}

.card-kicker {
    margin-bottom: 0.5rem;
    font-size: 0.65rem;
}

.feature-caption h2 {
    margin-bottom: 0;
    font-size: 1.5rem;
    letter-spacing: -0.05em;
}

.feature-caption>p {
    margin-bottom: 0;
    color: #66675f;
    font-size: 0.85rem;
    line-height: 1.5;
}

.feature-caption>.v-icon {
    color: #ae4f35;
}

.work-section {
    padding-top: 2.5rem;
    border-top: 1px solid #c5c3ba;
}

.section-heading {
    display: flex;
    align-items: flex-end;
    justify-content: space-between;
    margin-bottom: 1rem;
}

.section-heading .kicker {
    margin-bottom: 0.6rem;
}

.section-heading h2 {
    margin-bottom: 0;
    font-size: clamp(2rem, 4vw, 3rem);
    font-weight: 600;
    letter-spacing: -0.06em;
}

.work-count {
    padding-bottom: 0.35rem;
    color: #77786e;
    font-size: 0.75rem;
    letter-spacing: 0.08em;
}

.work-row {
    display: grid;
    align-items: center;
    grid-template-columns: minmax(180px, 0.72fr) minmax(0, 1.4fr) auto;
    gap: clamp(1.25rem, 4vw, 3.5rem);
    padding: 1.5rem 0;
    border-top: 1px solid #c5c3ba;
    color: inherit;
    text-decoration: none;
}

.work-image {
    overflow: hidden;
    border: 1px solid #c5c3ba;
    background: #d3d0c7;
}

.game-image,
.research-image {
    height: 150px;
}

.research-image {
    background: #f2f0e9;
}

.work-copy .card-kicker {
    margin-bottom: 0.7rem;
}

.work-copy h3 {
    margin-bottom: 0.5rem;
    font-size: clamp(1.25rem, 2.5vw, 1.8rem);
    font-weight: 600;
    letter-spacing: -0.05em;
}

.work-copy>p:last-child {
    max-width: 35rem;
    margin-bottom: 0;
    color: #66675f;
    font-size: 0.9rem;
    line-height: 1.65;
}

.row-link {
    white-space: nowrap;
}

.row-link .v-icon {
    margin-left: 0.2rem;
    color: #ae4f35;
}

.home-footer {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 1rem;
    margin-top: 2rem;
    padding: 1.5rem 0 0.5rem;
    border-top: 3px solid #ae4f35;
}

.home-footer p {
    margin-bottom: 0;
    color: #66675f;
    font-size: 0.9rem;
}

.home-footer>div {
    display: flex;
    gap: 1.5rem;
}

.home-footer a {
    color: #ae4f35;
}

@media (max-width: 760px) {
    .intro-layout {
        grid-template-columns: 1fr;
        gap: 2.5rem;
        padding-top: 0.75rem;
        padding-bottom: 4rem;
    }

    .feature-image {
        height: min(65vw, 380px);
        min-height: 240px;
    }

    .work-row {
        grid-template-columns: minmax(120px, 0.7fr) minmax(0, 1.3fr);
        gap: 1.25rem;
    }

    .row-link {
        grid-column: 2;
        margin-top: -0.5rem;
    }
}

@media (max-width: 480px) {
    .feature-caption {
        grid-template-columns: 1fr auto;
    }

    .feature-caption>p {
        grid-column: 1;
    }

    .feature-caption>.v-icon {
        grid-column: 2;
        grid-row: 1 / span 2;
    }

    .work-row {
        grid-template-columns: 1fr;
    }

    .game-image,
    .research-image {
        height: 190px;
    }

    .row-link {
        grid-column: 1;
        margin-top: 0;
    }

    .home-footer {
        align-items: flex-start;
        flex-direction: column;
    }
}
</style>
