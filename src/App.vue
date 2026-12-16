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
              <RoundsTable />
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
          <ResultsTable :results="gameResults" />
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

      gameResults: [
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
      ],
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
