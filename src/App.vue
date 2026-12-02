<script setup lang="ts">
import { computed, onUnmounted, ref } from 'vue'

interface Reason {
  text: string
  category: 'people' | 'small joys' | 'possibilities' | 'the world' | 'spirituality'
}

const search = ref('')
const activeCategory = ref<Reason['category'] | 'all'>('all')
const playback = ref<'idle' | 'speaking' | 'paused'>('idle')
const playbackMessage = ref('')
const dailyPick = ref({ number: 1, text: '' })
let activeUtterance: SpeechSynthesisUtterance | null = null

const reasons: Reason[] = [
  { text: 'To make your parents proud and to discover what makes you proud of yourself.', category: 'people' },
  { text: 'To discover a kind of courage you have not needed yet.', category: 'possibilities' },
  { text: 'To sit with your family again and hear the stories you know by heart.', category: 'people' },
  { text: 'To sing along when your favourite artist finally plays your song live.', category: 'small joys' },
  { text: 'To hear a song you love and feel it find you at just the right moment.', category: 'small joys' },
  { text: 'To travel somewhere new, meet its people, and bring home a story of your own.', category: 'the world' },
  { text: 'To meet someone who feels like a friend before you know their whole story.', category: 'people' },
  { text: 'To be the person who helps someone else feel a little less alone.', category: 'people' },
  { text: 'To build a family in whatever way feels right for you.', category: 'possibilities' },
  { text: 'To bring home a pet and learn all the little things that make them themselves.', category: 'small joys' },
  { text: 'To look back one day and feel proud that you kept going.', category: 'possibilities' },
  { text: 'To meet the people whose work has meant so much to you.', category: 'people' },
  { text: 'To laugh so hard that you have to stop and catch your breath.', category: 'small joys' },
  { text: 'To feel happy tears arrive when you least expect them.', category: 'small joys' },
  { text: 'To taste your favourite meal slowly, one perfect bite at a time.', category: 'small joys' },
  { text: 'To watch your siblings become more and more themselves.', category: 'people' },
  { text: 'To finish a difficult school day and realise you made it through.', category: 'possibilities' },
  { text: 'To choose a tattoo that tells a little piece of your story.', category: 'possibilities' },
  { text: 'To grin until your cheeks ache and you cannot explain why.', category: 'small joys' },
  { text: 'To turn an online friendship into a real-life memory, if and when you are ready.', category: 'people' },
  { text: 'To meet someone who treats your heart with the care it has always deserved.', category: 'people' },
  { text: 'To let a scoop of ice cream melt a little on a warm summer afternoon.', category: 'small joys' },
  { text: 'To wrap both hands around a mug of hot chocolate on a cold day.', category: 'small joys' },
  { text: 'To open the curtains and find a world made quiet and white by fresh snow.', category: 'the world' },
  { text: 'To watch the evening sky turn gold, rose, and every colour in between.', category: 'the world' },
  { text: 'To look up at a clear night and find more stars than you can count.', category: 'the world' },
  { text: 'To read a story that puts words to a feeling you thought was yours alone.', category: 'small joys' },
  { text: 'To notice the first bright flowers returning after a long winter.', category: 'the world' },
  { text: 'To watch autumn leaves turn the familiar street into something new.', category: 'the world' },
  { text: 'To explore the places on your travel wish list, one unforgettable journey at a time.', category: 'the world' },
  { text: 'To learn a new language and recognise your first words in the wild.', category: 'possibilities' },
  { text: 'To draw something just for yourself and enjoy the making of it.', category: 'possibilities' },
  { text: 'To share your story when you are ready, and perhaps help someone feel understood.', category: 'people' },
  { text: 'To be greeted at the door by a puppy who thinks you are the best part of the day.', category: 'small joys' },
  { text: 'To hear a little child laugh at a game you made up together.', category: 'small joys' },
  { text: 'To say exactly what you feel, let out a good swear, and feel the tension loosen.', category: 'small joys' },
  { text: 'To jump on a trampoline and remember what it feels like to be weightless.', category: 'small joys' },
  { text: 'To have ice cream for no reason other than it sounds lovely.', category: 'small joys' },
  { text: 'To lie beneath the night sky and let the stars take their time.', category: 'the world' },
  { text: 'To find pictures and animals in the clouds as they drift by.', category: 'the world' },
  { text: 'To step out of a warm shower and slip into fresh, clean sheets.', category: 'small joys' },
  { text: 'To feel seen when someone remembers a small thing that matters to you.', category: 'people' },
  { text: 'To hear someone say, “I saw this and thought of you.”', category: 'people' },
  { text: 'To hear “I love you” from someone whose voice feels like home.', category: 'people' },
  { text: 'To feel the soft relief that can come after a long, honest cry.', category: 'small joys' },
  { text: 'To stand in a patch of sunshine and feel its warmth on your face.', category: 'the world' },
  { text: 'To have someone put their phone away and listen to all of what you mean.', category: 'people' },
  { text: 'To make a celebration of commitment in a way that feels true to you.', category: 'possibilities' },
  { text: 'To unwrap your favourite chocolate bar and save the best piece for last.', category: 'small joys' },
  { text: 'To wear something new and feel a little more like yourself in it.', category: 'small joys' },
  { text: 'To hear a clever pun and laugh before you can help yourself.', category: 'small joys' },
  { text: 'To tear into a warm loaf of really good bread.', category: 'small joys' },
  { text: 'To hold a little person you love and feel the whole room grow quiet.', category: 'people' },
  { text: 'To celebrate a milestone that once felt impossibly far away.', category: 'possibilities' },
  { text: 'To wake from a lovely dream and carry its warmth into the morning.', category: 'small joys' },
  { text: 'To breathe in that clean, earthy smell just before the rain.', category: 'the world' },
  { text: 'To listen to rain tap gently against the roof while you are somewhere safe.', category: 'the world' },
  { text: 'To find a song, let it take over, and dance however you like.', category: 'small joys' },
  { text: 'To spend time with the people who make ordinary days feel softer.', category: 'people' },
  { text: 'To try a new recipe, make a mess, and taste the result together.', category: 'small joys' },
  { text: 'To hear your favourite song come on when you were not expecting it.', category: 'small joys' },
  { text: 'To step onto a stage and feel the bright, brave rush of being there.', category: 'possibilities' },
  { text: 'To share what you know and make the world a little kinder or more curious.', category: 'people' },
  { text: 'To wake slowly while breakfast waits within arm’s reach.', category: 'small joys' },
  { text: 'To settle into your seat as the theatre lights begin to dim.', category: 'small joys' },
  { text: 'To make pancakes for dinner and decide that breakfast tastes even better at night.', category: 'small joys' },
  { text: 'To find peace in a prayer, a mantra, a temple visit, or a quiet moment of reflection.', category: 'spirituality' },
  { text: 'To learn that forgiveness can be gentle, gradual, and yours to choose.', category: 'possibilities' },
  { text: 'To run through a garden while water balloons burst into laughter.', category: 'small joys' },
  { text: 'To open a new book by an author who already feels like an old friend.', category: 'small joys' },
  { text: 'To catch the little glow of fireflies on a summer evening.', category: 'the world' },
  { text: 'To celebrate another birthday in a way that feels like you.', category: 'people' },
  { text: 'To experience the light and stories of a Sanatan festival—Diwali lamps, Holi colours, or Janmashtami songs.', category: 'spirituality' },
  { text: 'To discover that someone has been quietly cheering you on.', category: 'people' },
  { text: 'To spend an unhurried afternoon with someone you love.', category: 'people' },
  { text: 'To walk into a room and feel, little by little, that you belong there.', category: 'people' },
  { text: 'To become curious about something and follow that curiosity wherever it goes.', category: 'possibilities' },
  { text: 'To take the first sip of a drink you have been looking forward to.', category: 'small joys' },
  { text: 'To make a playlist for this chapter, then another for the one after it.', category: 'small joys' },
  { text: 'To watch one more episode and find out what happens next.', category: 'small joys' },
  { text: 'To lose track of time in a conversation that keeps finding new things to say.', category: 'people' },
  { text: 'To return to a familiar place and notice how it still welcomes you.', category: 'the world' },
  { text: 'To find a new favourite, even in a place you thought you knew by heart.', category: 'the world' },
  { text: 'To pull a warm blanket close and let yourself rest for a while.', category: 'small joys' },
  { text: 'To tell someone you trust that you could use a little company.', category: 'people' },
  { text: 'To share a quiet moment with someone who helps you feel safe.', category: 'people' },
  { text: 'To receive a hug that gives you room to breathe and does not ask you to explain.', category: 'people' },
  { text: 'To sing badly and loudly with the friends who sing along anyway.', category: 'people' },
  { text: 'To watch the miles roll by with good company and nowhere urgent to be.', category: 'the world' },
  { text: 'To take a pilgrimage to a place that feels sacred to you, near home or far away.', category: 'spirituality' },
  { text: 'To say yes to a small, safe adventure that makes the day feel different.', category: 'possibilities' },
  { text: 'To feel cool sand shift beneath your feet at the edge of the shore.', category: 'the world' },
  { text: 'To wait for a wave, then laugh as it rushes over your toes.', category: 'the world' },
  { text: 'To watch a thunderstorm from somewhere warm, dry, and comfortable.', category: 'the world' },
  { text: 'To travel across India, from the Himalayas to the coast, at your own pace.', category: 'the world' },
  { text: 'To taste a favourite dish and remember how good familiar comfort can be.', category: 'small joys' },
  { text: 'To wake on a festive morning and take your time with the day.', category: 'small joys' },
  { text: 'To see a hard day turn around in one small, unexpected way.', category: 'possibilities' },
  { text: 'To hear a kind word and let yourself believe it, even for a moment.', category: 'people' },
  { text: 'To look back years from now and know you stayed for the next page.', category: 'possibilities' },
]

const visibleReasons = computed(() => {
  const query = search.value.trim().toLocaleLowerCase()
  return reasons
    .map((reason, index) => ({ ...reason, number: index + 1 }))
    .filter(({ text, category }) => (
      text.toLocaleLowerCase().includes(query)
      && (activeCategory.value === 'all' || category === activeCategory.value)
    ))
})

const categories: { value: Reason['category'] | 'all'; label: string }[] = [
  { value: 'all', label: 'All reminders' },
  { value: 'people', label: 'People' },
  { value: 'small joys', label: 'Small joys' },
  { value: 'possibilities', label: 'Possibilities' },
  { value: 'the world', label: 'The world' },
  { value: 'spirituality', label: 'Faith & tradition' },
]

function pickReason() {
  const index = Math.floor(Math.random() * reasons.length)
  dailyPick.value = { number: index + 1, text: reasons[index].text }
}

const spokenText = computed(() => [
  'One hundred reasons to stay alive. A gentle reminder for a difficult day.',
  'You do not have to solve everything right now. Just stay for this breath, and then the next.',
  ...reasons.map(({ text }, index) => `Reason ${index + 1}. ${text}`),
  'And one last thing. You are a beautiful person. Your story is still unfolding. Please reach out to someone you trust and let them sit with you.',
].join(' '))

function toggleReading() {
  playbackMessage.value = ''

  if (!('speechSynthesis' in window)) {
    playbackMessage.value = 'Audio reading is not available in this browser. You can still read the list at your own pace.'
    return
  }

  if (playback.value === 'speaking') {
    window.speechSynthesis.pause()
    playback.value = 'paused'
    return
  }

  if (playback.value === 'paused') {
    window.speechSynthesis.resume()
    playback.value = 'speaking'
    return
  }

  activeUtterance = new SpeechSynthesisUtterance(spokenText.value)
  activeUtterance.lang = 'en-GB'
  activeUtterance.rate = 0.94
  activeUtterance.onend = () => {
    playback.value = 'idle'
    activeUtterance = null
  }
  activeUtterance.onerror = () => {
    playback.value = 'idle'
    activeUtterance = null
    playbackMessage.value = 'Audio reading stopped. You can continue reading the list here.'
  }

  window.speechSynthesis.cancel()
  window.speechSynthesis.speak(activeUtterance)
  playback.value = 'speaking'
}

function stopReading() {
  window.speechSynthesis?.cancel()
  activeUtterance = null
  playback.value = 'idle'
  playbackMessage.value = ''
}

onUnmounted(stopReading)

dailyPick.value = { number: 1, text: reasons[0].text }
</script>

<template>
  <div class="site-shell">
    <header class="topbar">
      <a class="brand" href="#" aria-label="A Little Reminder home">
        <span class="brand-mark" aria-hidden="true">✳</span>
        <span>A Little Reminder</span>
      </a>
      <a class="topbar-link" href="#reasons">Find your next reason <span aria-hidden="true">↘</span></a>
    </header>

    <main>
      <section class="hero" aria-labelledby="page-title">
        <div class="hero-copy">
          <p class="eyebrow"><span></span> A little hope, made personal</p>
          <h1 id="page-title">There is more<br />to <em>come.</em></h1>
          <p class="intro">
            If today feels impossibly heavy, you do not have to figure out your whole
            life. Stay for this moment. For the people who love you, the journeys still
            ahead, and the beautiful parts of you that are still becoming.
          </p>
          <div class="hero-actions">
            <a class="primary-link" href="#reasons">Find one small reason <span aria-hidden="true">↓</span></a>
            <button
              class="listen-button"
              type="button"
              :aria-pressed="playback === 'speaking'"
              @click="toggleReading"
            >
              <span aria-hidden="true">{{ playback === 'speaking' ? 'Ⅱ' : '▶' }}</span>
              {{ playback === 'speaking' ? 'Pause reading' : playback === 'paused' ? 'Keep listening' : 'Listen to the list' }}
            </button>
            <button v-if="playback !== 'idle'" class="stop-button" type="button" @click="stopReading">
              Stop
            </button>
          </div>
          <p v-if="playbackMessage" class="playback-message" role="status">{{ playbackMessage }}</p>
          <p v-else class="byline">Take your time <span>·</span> You can start anywhere</p>
          <div class="daily-pick" aria-live="polite">
            <div class="daily-pick-copy">
              <span class="daily-pick-label">A reason for right now <span aria-hidden="true">✳</span></span>
              <p><span>{{ String(dailyPick.number).padStart(2, '0') }}</span>{{ dailyPick.text }}</p>
            </div>
            <button type="button" class="shuffle-button" aria-label="Show me another reason" @click="pickReason">
              <span aria-hidden="true">↻</span>
            </button>
          </div>
          <div class="hero-details" aria-label="About this page">
            <span><strong>100</strong> gentle reminders</span>
            <span><strong>1</strong> moment at a time</span>
            <span><strong>Always</strong> here to revisit</span>
          </div>
        </div>
        <div class="hero-art" role="img" aria-label="Illustration of a sunrise over a green hillside">
          <div class="art-grain"></div>
          <div class="sun-halo"></div>
          <div class="sun"></div>
          <div class="art-caption">The next<br />chapter is<br /><em>unwritten.</em></div>
          <div class="art-spark spark-one">✳</div>
          <div class="art-spark spark-two">✦</div>
          <div class="art-heart">♡</div>
          <div class="hill hill-back"></div>
          <div class="hill hill-front"></div>
          <div class="flower flower-one"><i></i></div>
          <div class="flower flower-two"><i></i></div>
          <div class="flower flower-three"><i></i></div>
          <span class="art-label">A little light, even here</span>
        </div>
      </section>

      <section class="reasons-section" aria-labelledby="reasons-title">
        <div id="reasons" class="section-heading">
          <div>
            <p class="eyebrow"><span></span> Keep this close</p>
            <h2 id="reasons-title">A hundred reasons, one at a time.</h2>
            <p class="section-intro">
              Showing {{ visibleReasons.length }} of 100 reminders. You do not have to feel every one;
              just see if one feels possible today.
            </p>
          </div>
          <label class="search-box">
            <span class="sr-only">Search the reasons</span>
            <span aria-hidden="true">⌕</span>
            <input v-model="search" type="search" placeholder="Find a little thing…" />
          </label>
        </div>

        <div class="category-filters" role="group" aria-label="Filter reminders by category">
          <button
            v-for="category in categories"
            :key="category.value"
            type="button"
            class="category-chip"
            :class="{ 'category-chip--active': activeCategory === category.value }"
            :aria-pressed="activeCategory === category.value"
            @click="activeCategory = category.value"
          >
            <i v-if="category.value !== 'all'" class="dot" :class="`dot-${category.value.replace(' ', '-')}`"></i>
            {{ category.label }}
          </button>
        </div>

        <p v-if="(search || activeCategory !== 'all') && visibleReasons.length === 0" class="empty-state">
          Nothing matched that search. Try another word, or simply begin at the top.
        </p>
        <ol v-else class="reason-grid">
          <li
            v-for="reason in visibleReasons"
            :key="reason.number"
            class="reason-card"
            :class="`reason-card--${reason.category.replace(' ', '-')}`"
          >
            <span class="reason-number">{{ String(reason.number).padStart(2, '0') }}</span>
            <span class="reason-text">{{ reason.text }}</span>
            <span class="reason-spark" aria-hidden="true">✳</span>
          </li>
        </ol>
        <p class="list-note">The original list left out numbers 75–84. Ten new reminders fill that gap.</p>
      </section>

      <section class="closing-note" aria-labelledby="closing-title">
        <div class="closing-icon" aria-hidden="true">♡</div>
        <div>
          <p class="eyebrow">Before you go</p>
          <h2 id="closing-title">You are a beautiful person.<br /><em>There is room for you here.</em></h2>
          <p>
            Life can be hard, and you do not have to carry it by yourself. Take this one
            moment at a time. If you can, tell someone you trust how things feel and let
            them stay close.
          </p>
        </div>
      </section>

      <aside class="support-note" aria-label="Support options">
        <span class="support-icon" aria-hidden="true">✳</span>
        <p>
          If you may hurt yourself or are in immediate danger, contact your local
          emergency services now. If you need someone to talk to, <a href="https://findahelpline.com/" target="_blank" rel="noreferrer">Find A Helpline</a>
          can help you find free, confidential support in your country.
        </p>
      </aside>
    </main>

    <footer class="footer">
      <a class="brand" href="#">
        <span class="brand-mark" aria-hidden="true">✳</span>
        <span>A Little Reminder</span>
      </a>
      <span>Made with care. Come back whenever you need.</span>
    </footer>
  </div>
</template>
