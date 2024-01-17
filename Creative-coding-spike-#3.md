

## Analyseren

Voor mijn derde roulet heb ik een interessante opdracht gekregen.

#### `HORRIFIC POST-APOCOLIPTIC WAVE`

Ik ben begonnen met inspiratie zoeken, en gelukkig is het apocalyptische thema populair. Ideeën kwamen meteen bij me op. Daarna maakte ik een moodboard voor mijn roulete-concept. Ik dacht meteen aan een klein meer op een donkere nacht met bloed in het water of bloedsporen.

<img width="931" alt="Screenshot 2023-12-22 at 12 26 27" src="https://github.com/Marwaxhello/back-to-static-creative-coding/assets/112861555/36296a4e-6f68-4f27-b885-d28a736aef22">

## Ontwerpen

#### Schetsen
<img width="400" alt="Screenshot 2023-12-22 at 12 56 52" src="https://github.com/Marwaxhello/back-to-static-creative-coding/assets/112861555/b64b02e3-b26e-4d23-b4a9-20c421d97165">

#### Breakdown schets
<img width="400" alt="Screenshot 2023-12-22 at 12 56 33" src="https://github.com/Marwaxhello/back-to-static-creative-coding/assets/112861555/2a82f0bd-4f0c-4ce7-abe1-382b49bdb8ab">


## Bouwen

**Mappenstructuur/Componenten**

<img width="250" alt="Screenshot 2024-01-17 at 09 35 38" src="https://github.com/Marwaxhello/back-to-static-creative-coding/assets/112861555/940ccebf-245a-4d0e-a6c2-90d4309c19b2">

Hier heb ik drie afbeeldingen van golven geïmplementeerd. Je kunt ook mijn codestructuur bekijken.

```html
    <section class="waveWrapper waveAnimation">
    <article class="waveWrapperInner bgTop">
      <aside
        class="wave waveTop"
        style="background-image: url('http://front-end-noobs.com/jecko/img/wave-top.png')"
      ></aside>
    </article>

    <article class="waveWrapperInner bgMiddle">
      <aside
        class="wave waveMiddle"
        style="background-image: url('http://front-end-noobs.com/jecko/img/wave-mid.png')"
      ></aside>
    </article>

    <article class="waveWrapperInner bgBottom">
      <aside
        class="wave waveBottom"
        style="background-image: url('http://front-end-noobs.com/jecko/img/wave-bot.png')"
      ></aside>
    </article>

    <img src="./bloody-handprint-4.png" alt="bloody handprint" loading="lazy" />
    </section>

```
```css
 .waveWrapper {
    overflow: hidden;
    position: absolute;
    left: 0;
    right: 0;
    bottom: 0;
    top: 0;
    margin: auto;
  }
  .waveWrapperInner {
    position: absolute;
    width: 100%;
    overflow: hidden;
    height: 100%;
    bottom: -1px;
    background-image: linear-gradient(to top, #260606 20%, #1a1a28 80%);
  }
```

```css
  .wave {
    position: absolute;
    left: 0;
    width: 200%;
    height: 100%;
    background-repeat: repeat no-repeat;
    background-position: 0 bottom;
    transform-origin: center bottom;
  }
  .waveTop {
    background-size: 50% 100px;
  }
  .waveAnimation .waveTop {
    animation: move-wave 3s;
    -webkit-animation: move-wave 3s;
    -webkit-animation-delay: 1s;
    animation-delay: 1s;
  }
  .waveMiddle {
    background-size: 50% 120px;
  }
  .waveAnimation .waveMiddle {
    animation: move_wave 10s linear infinite;
  }
  .waveBottom {
    background-size: 50% 100px;
  }
  .waveAnimation .waveBottom {
    animation: move_wave 15s linear infinite;
  }

  @keyframes move_wave {
    0% {
      transform: translateX(0) translateZ(0) scaleY(1);
    }
    50% {
      transform: translateX(-25%) translateZ(0) scaleY(0.55);
    }
    100% {
      transform: translateX(-50%) translateZ(0) scaleY(1);
    }
  }
```

```css
  @import url("https://fonts.cdnfonts.com/css/apocalypse");

  h1 {
    font-family: "Apocalypse", sans-serif;
    font-size: 7em;
    color: #b00808;
    position: absolute;
    left: 1em;
    margin-top: 2em;
    z-index: 999; /* Ensure the h1 is on top */
    animation:
      fallHard 2s cubic-bezier(0.4, 0, 0.2, 1),
      fall 5s ease-in-out; /* Combine both animations */
    text-align: left;
  }

  /* Keyframes */
  @keyframes fallHard {
    0% {
      transform: translateY(-100vh);
    }

    50% {
      transform: translateY(-25vh);
      opacity: 1;
    }

    25%,
    55%,
    75%,
    87%,
    97%,
    100% {
      transform: translateY(0);
    }
  }
```

```css
  img {
    position: absolute;
    top: 40%;
    left: 60%;
    z-index: 1000;
    rotate: 9deg;
    animation: glitch 4s linear infinite;
    width: 400px;
    height: 450px;
  }

  @keyframes glitch {
    2%,
    64% {
      transform: translate(2px, 0) skew(0deg);
    }
    4%,
    60% {
      transform: translate(-2px, 0) skew(0deg);
    }
    62% {
      transform: translate(0, 0) skew(5deg);
    }
  }
```
**Media Queries**

```css
  /* Media Queries Tablet */
  @media only screen and (min-width: 601px) and (max-width: 1024px) {
    h1 {
      font-size: 4em;
      left: 1.4em;
      top:20%;
      
    }

    p {
      font-size: 1.2em;
      width: 80%;
      top: 50%;
      left: 50%;
      transform: translate(-50%, -50%);
    }

    img {
      top: 55%;
      left: 65%;
      transform: translateX(-50%);
      width: 300px;
      height: 350px;
    }
  }

  /* Media Queries Mobile */
  @media (max-width: 600px) {
    h1 {
      font-size: 3em;
      left: 0.7em;
      right: 1em;
      margin-right: 2em;
      /* top:30%; */
    }

    p {
      font-size: 0.8em;
      width: 78%;
      top: 45%;
      margin-left: 4.5em;
      right: 1em;
    }

    img {
      top: 58%;
      width: 200px;
      height: 250px;
    }
  }
```

## Integreren
De creative-coding website heb ik live gezet met Netlifly.

<img width="600" alt="Screenshot 2023-12-22 at 10 39 25" src="https://github.com/Marwaxhello/back-to-static-creative-coding/assets/112861555/31beb47a-5594-4254-aab9-55de700cc210">

## Testen

### Lighthouse test
Ik heb een lighthouse-test uitgevoerd om zowel de prestaties als de toegankelijkheid te beoordelen, en de resultaten zijn buitengewoon positief!

<img width="600" alt="Screenshot 2024-01-16 at 19 53 17" src="https://github.com/Marwaxhello/back-to-static-creative-coding/assets/112861555/73693d23-afda-41b2-bbf8-de092340b032">


### Responsive

`Mobile`

<img width="200" alt="Screenshot 2023-12-22 at 13 12 59" src="https://github.com/Marwaxhello/back-to-static-creative-coding/assets/112861555/92d852f3-a120-4474-ac7d-9649804ad787">

`Tablet`

<img width="300" alt="Screenshot 2023-12-22 at 13 24 53" src="https://github.com/Marwaxhello/back-to-static-creative-coding/assets/112861555/88e6c178-e754-49f3-9a15-6bb99e7e89c3">

`Desktop`

<img width="600" alt="Screenshot 2023-12-22 at 13 14 28" src="https://github.com/Marwaxhello/back-to-static-creative-coding/assets/112861555/f7650e9b-af93-4e22-9cf3-06718e99eef9">

