---
title: About Bob Running
layout: default
description: Learn about Bob Running, a solo acoustic artist performing classic country, outlaw country, and Americana in Northern Kentucky and Cincinnati.
permalink: /about.html
---

<main class="about-page">
  <header
    class="about-hero"
    style="
      background-image:
        linear-gradient(
          180deg,
          transparent 45%,
          rgba(15, 13, 11, 0.92) 100%
        ),
        url('{{ "/assets/images/Cover-Image.PNG" | relative_url }}');
    "
  >
    <div class="about-hero__content">
      <p class="section-kicker">About the artist</p>

      <h1>Bob Running</h1>

      <p class="about-hero__tagline">
        {{ site.data.artist.tagline }}
      </p>
    </div>
  </header>

  <section class="about-story">
    <div class="about-story__heading">
      <p class="section-kicker">The story</p>

      <h2>
        Original songs. Everyday life.
      </h2>
    </div>

    <div class="about-story__body">
      <p class="about-story__lead">
        I play solo acoustic shows, mixing my own songs with covers of classic
        country, outlaw country, and Americana tunes.
        I grew up in Central Florida and started playing guitar as a teenager,
        though I was making up songs in my head before I knew how to play.
        Northern Kentucky has been home for the past 30 years.
      </p>

      <p>
        I played in rock bands in the ’80s, but acoustic music has always been
        part of what I do. Johnny Cash, Waylon Jennings, and Willie Nelson are
        big influences, along with Chris Stapleton and Tyler Childers. So are
        Jimi Hendrix and Led Zeppelin. I’ve always admired artists who do
        things their own way.
      </p>

      <p>
        My songs tend to come from everyday life and hard times. An interesting
        phrase is usually where a song starts. “Corner Store” draws on details
        from my own childhood. The store I grew up with is still there, though
        it’s no longer a mom-and-pop place. In the song, it’s gone. Some details
        come straight from life; others change as the song takes shape.
      </p>

      <p>
        I still enjoy coming up with new musical ideas. That’s what keeps me
        writing and playing.
      </p>
    </div>
  </section>

  <section class="about-identity">
    <div class="about-identity__statement">
      <p class="section-kicker">The sound</p>

      <h2>
        {{ site.data.artist.description }}
      </h2>
    </div>

    <div class="about-identity__details">
      <dl>
        <div>
          <dt>Based in</dt>
          <dd>{{ site.data.artist.location }}</dd>
        </div>

        <div>
          <dt>Format</dt>
          <dd>Solo acoustic performance</dd>
        </div>

        <div>
          <dt>Style</dt>
          <dd>Classic country, outlaw country, and Americana</dd>
        </div>
      </dl>
    </div>
  </section>

  <section class="about-cta">
    <div>
      <p class="section-kicker">Now booking</p>

      <h2>Bring classic acoustic country to your venue.</h2>

      <p>
        I’m available for taverns, breweries, restaurants, listening
        rooms, festivals, songwriter nights, and private events.
      </p>
    </div>

    <div class="about-cta__actions">
      <a class="button button--primary" href="{{ '/book/' | relative_url }}">
        Book Bob
      </a>

      <a class="button button--secondary" href="{{ '/epk/' | relative_url }}">
        View EPK
      </a>
    </div>
  </section>
</main>
