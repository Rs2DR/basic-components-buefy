<template>
  <div class="admin-questions">
    <h2 v-if="title" class="title is-5 is-spaced mb-2">{{ title }}</h2>
    <p v-if="description" class="subtitle is-6 mb-4">{{ description }}</p>

    <b-table
      ref="questionsTable"
      :data="questions"
      custom-row-key="id"
      detail-key="id"
      detailed
      :mobile-cards="false"
      scrollable
      bordered
      striped
      hoverable
      narrowed
      @click="toggleQuestion"
    >
      <b-table-column field="number" label="№ вопроса" :width="96" centered>
        <template #default="{ row }">
          {{ row.number }}
        </template>
      </b-table-column>

      <b-table-column field="round" label="Раунд" :width="120" centered>
        <template #default="{ row }">
          <b-tag type="is-light" size="is-small">{{ row.round }}</b-tag>
        </template>
      </b-table-column>

      <b-table-column field="text" label="Вопрос">
        <template #default="{ row }">
          {{ row.text }}
        </template>
      </b-table-column>

      <template #detail="{ row }">
        <p class="mb-3">
          <strong>Правильный ответ:</strong>
          {{ row.answer }}
        </p>

        <div
          class="is-flex is-flex-wrap-wrap is-align-items-center is-justify-content-space-between mb-2"
        >
          <p class="has-text-weight-semibold mb-0">
            Оценка команд
            <span class="has-text-grey has-text-weight-normal">— нажмите на число</span>
          </p>
          <b-tag type="is-light" size="is-small">от 0 до {{ maxScore }} баллов</b-tag>
        </div>

        <div class="admin-score-matrix-wrap">
          <div class="admin-score-matrix" role="group" aria-label="Оценки команд за вопрос">
            <div class="is-size-7 has-text-grey has-text-weight-semibold">Команда</div>
            <div
              v-for="score in scoreOptions"
              :key="'score-head-' + score"
              class="is-size-7 has-text-grey has-text-weight-semibold has-text-centered"
              aria-hidden="true"
            >
              {{ score }}
            </div>

            <template v-for="(team, teamIndex) in teams">
              <div
                :key="'score-team-' + team.id"
                class="is-size-7 has-text-weight-semibold admin-team-name"
              >
                {{ team.name }}
              </div>
              <button
                v-for="score in scoreOptions"
                :key="'score-' + team.id + '-' + score"
                type="button"
                class="button is-small admin-score-button"
                :class="row.scores[teamIndex] === score ? 'is-primary' : 'is-light'"
                :aria-pressed="row.scores[teamIndex] === score ? 'true' : 'false'"
                :aria-label="'Оценка команды ' + team.name + ': ' + score"
                @click="setScore(row, teamIndex, score)"
              >
                {{ score }}
              </button>
            </template>
          </div>
        </div>
      </template>
    </b-table>
  </div>
</template>

<script>
export default {
  name: 'AdminQuestions',

  props: {
    teams: {
      type: Array,
      required: true,
    },
    title: {
      type: String,
      default: 'Панель администратора',
    },
    description: {
      type: String,
      default:
        'Нажмите на строку вопроса, чтобы раскрыть детали. Оценка команде выставляется одним нажатием на число от 0 до 24.',
    },
  },

  data() {
    return {
      maxScore: 24,
      questions: [
        {
          id: 1,
          number: 1,
          round: 'Раунд 1',
          text: 'Какой химический элемент обозначается символом Fe?',
          answer: 'Железо.',
        },
        {
          id: 2,
          number: 2,
          round: 'Раунд 1',
          text: 'Столицей какого государства является город Канберра?',
          answer: 'Австралия.',
        },
        {
          id: 3,
          number: 3,
          round: 'Раунд 1',
          text: 'Как называется самая длинная река Европы?',
          answer: 'Волга.',
        },
        {
          id: 4,
          number: 4,
          round: 'Раунд 1',
          text: 'В каком году Юрий Гагарин совершил первый полёт в космос?',
          answer: 'В 1961 году.',
        },
        {
          id: 5,
          number: 5,
          round: 'Раунд 2',
          text: 'Кто автор романа «Мастер и Маргарита»?',
          answer: 'Михаил Булгаков.',
        },
        {
          id: 6,
          number: 6,
          round: 'Раунд 2',
          text: 'Какой газ преобладает в атмосфере Земли?',
          answer: 'Азот.',
        },
        {
          id: 7,
          number: 7,
          round: 'Раунд 2',
          text: 'Как называется наука, изучающая грибы?',
          answer: 'Микология.',
        },
        {
          id: 8,
          number: 8,
          round: 'Раунд 2',
          text: 'В каких единицах измеряется электрическое сопротивление?',
          answer: 'В омах.',
        },
        {
          id: 9,
          number: 9,
          round: 'Раунд 3',
          text: 'Какое из семи чудес света сохранилось до наших дней?',
          answer: 'Пирамида Хеопса.',
        },
        {
          id: 10,
          number: 10,
          round: 'Раунд 3',
          text: 'Кто написал «Лунную сонату»?',
          answer: 'Людвиг ван Бетховен.',
        },
        {
          id: 11,
          number: 11,
          round: 'Раунд 3',
          text: 'Какая страна является родиной чая как напитка?',
          answer: 'Китай.',
        },
        {
          id: 12,
          number: 12,
          round: 'Раунд 3',
          text: 'Как называется прибор для измерения атмосферного давления?',
          answer: 'Барометр.',
        },
      ],
    }
  },

  computed: {
    scoreOptions() {
      return Array.from({ length: this.maxScore + 1 }, (_, index) => index)
    },
  },

  created() {
    this.questions.forEach((question) => {
      this.$set(
        question,
        'scores',
        this.teams.map(() => 0)
      )
    })
  },

  methods: {
    toggleQuestion(row) {
      if (this.$refs.questionsTable) {
        this.$refs.questionsTable.toggleDetails(row)
      }
    },

    setScore(question, teamIndex, score) {
      this.$set(question.scores, teamIndex, score)
    },
  },
}
</script>

<style scoped>
.admin-questions ::v-deep .table > tbody > tr:not(.detail) {
  cursor: pointer;
}

.admin-score-matrix-wrap {
  overflow-x: auto;
}

.admin-score-matrix {
  display: grid;
  grid-template-columns: 92px repeat(25, minmax(26px, 1fr));
  gap: 4px;
  align-items: center;
  min-width: 842px;
}

.admin-team-name {
  overflow: hidden;
  padding-right: 0.25rem;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.admin-score-button {
  width: 100%;
  padding-right: 0;
  padding-left: 0;
}
</style>
