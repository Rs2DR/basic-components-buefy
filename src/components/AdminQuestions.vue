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

      <b-table-column label="Для игроков" :width="176" centered>
        <template #default="{ row }">
          <b-button
            v-if="activeQuestionId !== row.id"
            type="is-primary"
            size="is-small"
            icon-left="play"
            @click.native.stop="openQuestion(row)"
          >
            Открыть вопрос
          </b-button>
          <b-button
            v-else
            type="is-light"
            size="is-small"
            icon-left="stop"
            @click.native.stop="closeQuestion"
          >
            Закрыть вопрос
          </b-button>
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
            <span class="has-text-grey has-text-weight-normal">
              — двигайте ползунок и нажимайте «Оценить»
            </span>
          </p>
          <b-tag type="is-light" size="is-small">от 0 до {{ maxScore }} баллов</b-tag>
        </div>

        <div class="admin-score-list">
          <div v-for="(team, teamIndex) in teams" :key="team.id" class="admin-score-row">
            <span class="admin-score-name is-size-7 has-text-weight-semibold">
              {{ team.name }}
            </span>

            <div class="admin-score-slider">
              <input
                type="range"
                class="admin-score-range"
                min="0"
                :max="maxScore"
                step="1"
                :value="row.drafts[teamIndex]"
                :aria-label="'Оценка команды ' + team.name"
                @input="setDraft(row, teamIndex, $event.target.value)"
              />
            </div>

            <b-tag type="is-light" class="admin-score-value">
              {{ row.drafts[teamIndex] }}
            </b-tag>

            <b-button
              size="is-small"
              :type="isEvaluated(row, teamIndex) ? 'is-success' : 'is-primary'"
              :disabled="isEvaluated(row, teamIndex)"
              @click="rateTeam(row, teamIndex)"
            >
              {{ isEvaluated(row, teamIndex) ? 'Оценено' : 'Оценить' }}
            </b-button>
          </div>
        </div>
      </template>
    </b-table>

    <b-modal
      :active="activeQuestion !== null"
      has-modal-card
      :width="640"
      :can-cancel="['escape', 'outside']"
      aria-label="Вопрос для игроков"
      @close="closeQuestion"
    >
      <div v-if="activeQuestion" class="modal-card">
        <header class="modal-card-head">
          <p class="modal-card-title">Вопрос для игроков</p>
          <button type="button" class="delete" aria-label="Закрыть" @click="closeQuestion" />
        </header>

        <section class="modal-card-body">
          <div
            class="is-flex is-flex-wrap-wrap is-align-items-center is-justify-content-space-between mb-3"
          >
            <div>
              <b-tag type="is-primary" rounded class="mr-2">{{ activeQuestion.round }}</b-tag>
              <span class="has-text-weight-semibold">Вопрос {{ activeQuestion.number }}</span>
            </div>
            <span
              class="has-text-weight-bold"
              :class="timeLeft <= 10 ? 'has-text-danger' : 'has-text-primary'"
            >
              Таймер: {{ formattedTime }}
            </span>
          </div>

          <p class="title is-5 mb-4">{{ activeQuestion.text }}</p>

          <progress
            class="progress"
            :class="timeLeft <= 10 ? 'is-danger' : 'is-primary'"
            :value="timeLeft"
            :max="answerTime"
          >
            {{ formattedTime }}
          </progress>

          <p v-if="timeLeft > 0" class="is-size-7 has-text-grey mb-0">
            У игроков идёт отсчёт времени на ответ.
          </p>
          <p v-else class="is-size-7 has-text-danger has-text-weight-semibold mb-0">
            Время вышло — ответ больше не принимается.
          </p>
        </section>

        <footer class="modal-card-foot">
          <b-button type="is-light" @click="closeQuestion">Закрыть вопрос</b-button>
        </footer>
      </div>
    </b-modal>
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
        'Нажмите на строку вопроса, чтобы раскрыть детали и выставить оценки ползунками. Кнопка «Открыть вопрос» показывает вопрос игрокам.',
    },
    answerTime: {
      type: Number,
      default: 60,
    },
  },

  data() {
    return {
      maxScore: 24,
      activeQuestionId: null,
      timeLeft: 0,
      timerId: null,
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
    activeQuestion() {
      return this.questions.find((question) => question.id === this.activeQuestionId) || null
    },

    formattedTime() {
      const minutes = String(Math.floor(this.timeLeft / 60)).padStart(2, '0')
      const seconds = String(this.timeLeft % 60).padStart(2, '0')
      return `${minutes}:${seconds}`
    },
  },

  created() {
    this.questions.forEach((question) => {
      this.$set(
        question,
        'scores',
        this.teams.map(() => 0)
      )
      this.$set(
        question,
        'drafts',
        this.teams.map(() => 0)
      )
      this.$set(
        question,
        'evaluated',
        this.teams.map(() => false)
      )
    })
  },

  beforeDestroy() {
    this.stopTimer()
  },

  methods: {
    toggleQuestion(row) {
      if (this.$refs.questionsTable) {
        this.$refs.questionsTable.toggleDetails(row)
      }
    },

    setDraft(question, teamIndex, value) {
      this.$set(question.drafts, teamIndex, Number(value))
    },

    isEvaluated(question, teamIndex) {
      return (
        question.evaluated[teamIndex] &&
        question.scores[teamIndex] === question.drafts[teamIndex]
      )
    },

    rateTeam(question, teamIndex) {
      this.$set(question.scores, teamIndex, question.drafts[teamIndex])
      this.$set(question.evaluated, teamIndex, true)
    },

    openQuestion(row) {
      this.stopTimer()
      this.activeQuestionId = row.id
      this.startTimer()
    },

    closeQuestion() {
      this.stopTimer()
      this.activeQuestionId = null
      this.timeLeft = 0
    },

    startTimer() {
      this.timeLeft = this.answerTime
      this.timerId = setInterval(() => {
        if (this.timeLeft > 0) {
          this.timeLeft -= 1
        }

        if (this.timeLeft <= 0) {
          this.timeLeft = 0
          this.stopTimer()
        }
      }, 1000)
    },

    stopTimer() {
      if (this.timerId) {
        clearInterval(this.timerId)
        this.timerId = null
      }
    },
  },
}
</script>

<style scoped>
.admin-questions ::v-deep .table > tbody > tr:not(.detail) {
  cursor: pointer;
}

.admin-score-list {
  display: grid;
  gap: 0.5rem;
}

.admin-score-row {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 0.4rem 0.6rem;
}

.admin-score-name {
  flex: 0 0 90px;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.admin-score-slider {
  flex: 1 1 160px;
  min-width: 120px;
}

.admin-score-range {
  width: 100%;
  margin: 0;
  accent-color: #7957d5;
  cursor: pointer;
}

.admin-score-value {
  justify-content: center;
  min-width: 2.25rem;
}
</style>
