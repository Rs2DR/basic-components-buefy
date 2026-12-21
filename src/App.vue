<template>
  <main class="game-results">
    <section class="section">
      <div class="container">
        <h1 class="title is-spaced mb-2">Результаты игры</h1>
        <p class="subtitle is-6">
          Баллы команд, присутствие на игре, история результатов и панель администратора для
          оценивания вопросов.
        </p>

        <div class="results-layout">
          <div class="results-main">
            <div class="box mb-0">
              <h2 class="title is-5">Турнирная таблица</h2>
              <RoundsTable :team="currentTeam" :results="roundResults" :rounds="rounds" />
            </div>
          </div>

          <aside class="results-side">
            <div class="box mb-0">
              <TeamsAttendance
                title="Присутствие команд"
                description="Кто уже пришёл на игру, а кто ещё в пути."
                :teams="attendanceTeams"
              />
            </div>
          </aside>
        </div>

        <div class="box mt-5">
          <ResultsTable :results="gameResults" :team="currentTeam" />
        </div>

        <div class="box mt-5">
          <AdminQuestions :teams="attendanceTeams" />
        </div>
      </div>
    </section>
  </main>
</template>

<script>
import RoundsTable from './components/RoundsTable.vue'
import TeamsAttendance from './components/TeamsAttendance.vue'
import ResultsTable from './components/ResultsTable.vue'
import AdminQuestions from './components/AdminQuestions.vue'

const ROUNDS = [
  {
    id: 1,
    name: 'Раунд 1',
    questions: [
      {
        id: 101,
        text: 'Какой химический элемент обозначается символом Fe?',
        answer: 'Железо',
      },
      {
        id: 102,
        text: 'Столицей какого государства является город Канберра?',
        answer: 'Австралия',
      },
      {
        id: 103,
        text: 'Как называется самая длинная река Европы?',
        answer: 'Волга',
      },
      {
        id: 104,
        text: 'В каком году Юрий Гагарин совершил первый полёт в космос?',
        answer: '1961',
      },
      {
        id: 105,
        text: 'Сколько планет в Солнечной системе?',
        answer: '8',
      },
      {
        id: 106,
        text: 'Кто автор романа «Мастер и Маргарита»?',
        answer: 'Михаил Булгаков',
      },
      {
        id: 107,
        text: 'Какой газ преобладает в атмосфере Земли?',
        answer: 'Азот',
      },
      {
        id: 108,
        text: 'Как называется наука, изучающая грибы?',
        answer: 'Микология',
      },
      {
        id: 109,
        text: 'В каких единицах измеряется электрическое сопротивление?',
        answer: 'Ом',
      },
      {
        id: 110,
        text: 'Какое из семи чудес света сохранилось до наших дней?',
        answer: 'Пирамида Хеопса',
      },
    ],
  },
  {
    id: 2,
    name: 'Раунд 2',
    questions: [
      {
        id: 201,
        text: 'Кто написал «Лунную сонату»?',
        answer: 'Людвиг ван Бетховен',
      },
      {
        id: 202,
        text: 'Какая страна является родиной чая как напитка?',
        answer: 'Китай',
      },
      {
        id: 203,
        text: 'Как называется прибор для измерения атмосферного давления?',
        answer: 'Барометр',
      },
      {
        id: 204,
        text: 'Какой океан является самым большим на Земле?',
        answer: 'Тихий океан',
      },
      {
        id: 205,
        text: 'Сколько сторон у правильного шестиугольника?',
        answer: '6',
      },
      {
        id: 206,
        text: 'Какой художник написал картину «Мона Лиза»?',
        answer: 'Леонардо да Винчи',
      },
      {
        id: 207,
        text: 'Как называется ближайшая к Земле звезда?',
        answer: 'Солнце',
      },
      {
        id: 208,
        text: 'В какой стране были изобретены Олимпийские игры?',
        answer: 'Греция',
      },
      {
        id: 209,
        text: 'Какой металл при комнатной температуре находится в жидком состоянии?',
        answer: 'Ртуть',
      },
      {
        id: 210,
        text: 'Кто является автором сказки «Снежная королева»?',
        answer: 'Ганс Христиан Андерсен',
      },
    ],
  },
  {
    id: 3,
    name: 'Раунд 3',
    questions: [
      {
        id: 301,
        text: 'Как называется процесс перехода воды из жидкого состояния в газообразное?',
        answer: 'Испарение',
      },
      {
        id: 302,
        text: 'Какой город является столицей Японии?',
        answer: 'Токио',
      },
      {
        id: 303,
        text: 'Сколько минут в одном часе?',
        answer: '60',
      },
      {
        id: 304,
        text: 'Кто первым предложил периодическую систему химических элементов?',
        answer: 'Дмитрий Менделеев',
      },
      {
        id: 305,
        text: 'Как называется самая маленькая часть вещества, сохраняющая его свойства?',
        answer: 'Молекула',
      },
      {
        id: 306,
        text: 'В каком созвездии находится Полярная звезда?',
        answer: 'Малая Медведица',
      },
      {
        id: 307,
        text: 'Кто написал роман «Война и мир»?',
        answer: 'Лев Толстой',
      },
      {
        id: 308,
        text: 'Какой орган человека перекачивает кровь?',
        answer: 'Сердце',
      },
      {
        id: 309,
        text: 'Как называется единица измерения силы в Международной системе единиц?',
        answer: 'Ньютон',
      },
      {
        id: 310,
        text: 'Какое животное является символом мудрости в древнегреческой мифологии?',
        answer: 'Сова',
      },
    ],
  },
]

const TEAM_RESULTS = [
  {
    team: { id: 1, name: '«Эврика»', captain: 'Анна Соколова' },
    scores: [
      [5, 4, 5, 3, 4, 5, 2, 5, 4, 5],
      [4, 5, 3, 5, 4, 4, 5, 3, 4, 5],
      [5, 5, 4, 4, 5, 3, 5, 4, 5, 4],
    ],
  },
  {
    team: { id: 2, name: '«Квант»', captain: 'Михаил Орлов' },
    scores: [
      [4, 5, 4, 4, 3, 5, 5, 2, 4, 3],
      [5, 3, 4, 5, 5, 4, 3, 5, 4, 4],
      [4, 4, 5, 3, 5, 4, 4, 5, 3, 5],
    ],
  },
  {
    team: { id: 3, name: '«Логос»', captain: 'Елена Волкова' },
    scores: [
      [3, 4, 4, 5, 2, 4, 5, 4, 3, 4],
      [4, 4, 5, 2, 4, 3, 5, 4, 5, 3],
      [3, 5, 4, 4, 4, 5, 3, 4, 4, 5],
    ],
  },
  {
    team: { id: 4, name: '«Импульс»', captain: 'Дмитрий Лебедев' },
    scores: [
      [5, 3, 4, 2, 5, 4, 4, 3, 5, 2],
      [3, 4, 5, 4, 3, 5, 2, 4, 4, 4],
      [4, 4, 3, 5, 4, 3, 4, 5, 4, 3],
    ],
  },
  {
    team: { id: 5, name: '«Вектор»', captain: 'Ольга Никитина' },
    scores: [
      [2, 4, 3, 4, 4, 3, 5, 4, 2, 3],
      [4, 3, 4, 3, 0, 4, 4, 2, 5, 4],
      [3, 4, 4, 3, 4, 4, 5, 3, 4, 4],
    ],
  },
]

function buildResults(rounds, teamResults) {
  return teamResults.map(({ team, scores }) => ({
    team,
    answers: rounds.flatMap((round, roundIndex) =>
      round.questions.map((question, questionIndex) => ({
        questionId: question.id,
        answer: question.answer,
        points: scores[roundIndex][questionIndex],
      }))
    ),
  }))
}

const ROUND_RESULTS = buildResults(ROUNDS, TEAM_RESULTS)
const TEAMS = TEAM_RESULTS.map(({ team }) => team)

const GAME_HISTORY = [
  {
    id: 1,
    number: 1,
    team: '«Эврика»',
    date: '13 декабря 2026',
    standings: [
      { team: '«Эврика»', points: 128 },
      { team: '«Квант»', points: 123 },
      { team: '«Логос»', points: 118 },
      { team: '«Импульс»', points: 114 },
      { team: '«Вектор»', points: 105 },
    ],
  },
  {
    id: 2,
    number: 2,
    team: '«Квант»',
    date: '22 ноября 2026',
    standings: [
      { team: '«Квант»', points: 121 },
      { team: '«Эврика»', points: 112 },
      { team: '«Импульс»', points: 112 },
      { team: '«Логос»', points: 108 },
      { team: '«Вектор»', points: 101 },
    ],
  },
  {
    id: 3,
    number: 3,
    team: '«Логос»',
    date: '25 октября 2026',
    standings: [
      { team: '«Логос»', points: 116 },
      { team: '«Эврика»', points: 114 },
      { team: '«Квант»', points: 111 },
      { team: '«Вектор»', points: 111 },
      { team: '«Импульс»', points: 98 },
    ],
  },
  {
    id: 4,
    number: 4,
    team: '«Импульс»',
    date: '27 сентября 2026',
    standings: [
      { team: '«Импульс»', points: 110 },
      { team: '«Логос»', points: 106 },
      { team: '«Вектор»', points: 103 },
      { team: '«Квант»', points: 99 },
      { team: '«Эврика»', points: 95 },
    ],
  },
]

function buildScoreMatrix(rounds, totalPoints) {
  const questionCount = rounds.reduce((count, round) => count + round.questions.length, 0)
  const scores = []
  let remaining = totalPoints

  for (let index = 0; index < questionCount; index += 1) {
    const questionsLeft = questionCount - index
    const minScore = Math.max(0, remaining - (questionsLeft - 1) * 5)
    const maxScore = Math.min(5, remaining)
    const average = Math.round(remaining / questionsLeft)
    const score = Math.min(maxScore, Math.max(minScore, average))

    scores.push(score)
    remaining -= score
  }

  let cursor = 0
  return rounds.map((round) => round.questions.map(() => scores[cursor++]))
}

function buildGameRoundResults(rounds, standings) {
  const teamResults = standings.map((entry) => ({
    team: TEAMS.find((team) => team.name === entry.team) || { name: entry.team },
    scores: buildScoreMatrix(rounds, entry.points),
  }))

  return buildResults(rounds, teamResults)
}

function buildGameResults(games, firstGameResults) {
  return games.map((game, index) => ({
    ...game,
    rounds: ROUNDS,
    roundResults: index === 0 ? firstGameResults : buildGameRoundResults(ROUNDS, game.standings),
  }))
}

export default {
  name: 'App',

  components: {
    RoundsTable,
    TeamsAttendance,
    ResultsTable,
    AdminQuestions,
  },

  data() {
    return {
      currentTeam: { id: 1, name: '«Эврика»', captain: 'Анна Соколова' },
      rounds: ROUNDS,
      roundResults: ROUND_RESULTS,

      attendanceTeams: [
        {
          id: 1,
          name: '«Эврика»',
          captain: 'Анна Соколова',
          status: { text: 'На месте', type: 'is-success', icon: 'check-circle-outline' },
        },
        {
          id: 2,
          name: '«Квант»',
          captain: 'Михаил Орлов',
          status: { text: 'На месте', type: 'is-success', icon: 'check-circle-outline' },
        },
        {
          id: 3,
          name: '«Логос»',
          captain: 'Елена Волкова',
          status: { text: 'На месте', type: 'is-success', icon: 'check-circle-outline' },
        },
        {
          id: 4,
          name: '«Импульс»',
          captain: 'Дмитрий Лебедев',
          status: { text: 'Ожидается', type: 'is-light', icon: 'clock-outline' },
        },
        {
          id: 5,
          name: '«Вектор»',
          captain: 'Ольга Никитина',
          status: { text: 'Ожидается', type: 'is-light', icon: 'clock-outline' },
        },
      ],

      gameResults: buildGameResults(GAME_HISTORY, ROUND_RESULTS),
    }
  },
}
</script>

<style scoped>
.game-results .container {
  max-width: 1344px;
}

.results-layout {
  display: grid;
  grid-template-columns: minmax(0, 1fr);
  gap: 1.5rem;
  align-items: start;
}

.results-main,
.results-side {
  min-width: 0;
}

@media (min-width: 1360px) {
  .results-layout {
    grid-template-columns: minmax(0, 1fr) 380px;
    gap: 1.25rem;
  }
}
</style>
