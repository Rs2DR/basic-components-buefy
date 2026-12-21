<template>
  <div class="rounds-table">
    <div class="buttons mb-4">
      <b-button
        type="is-primary"
        icon-left="unfold-more-horizontal"
        :disabled="allExpanded"
        @click="expandAll"
      >
        Развернуть все раунды
      </b-button>
      <b-button
        type="is-light"
        icon-left="unfold-less-horizontal"
        :disabled="allCollapsed"
        @click="collapseAll"
      >
        Свернуть все раунды
      </b-button>
    </div>

    <b-table
      :data="results"
      :row-class="rowClass"
      :mobile-cards="false"
      scrollable
      bordered
      striped
      hoverable
      narrowed
    >
      <b-table-column field="team.name" label="Команда" sticky :width="160">
        <template #default="{ row }">
          <strong>{{ row.team.name }}</strong>
          <b-tag v-if="isCurrentTeam(row)" type="is-primary" size="is-small" class="ml-1">
            Вы
          </b-tag>
        </template>
      </b-table-column>

      <template v-for="(round, rIndex) in rounds">
        <b-table-column
          :key="'round-total-' + rIndex"
          :custom-key="'round-total-' + rIndex"
          :label="roundTitle(round, rIndex) + ' · Итог'"
          :width="152"
          centered
          header-class="has-background-light has-text-weight-bold"
          cell-class="has-background-light has-text-weight-bold"
        >
          <template #header="{ column }">
            <b-button
              class="round-toggle"
              size="is-small"
              :icon-left="expanded[rIndex] ? 'chevron-left' : 'chevron-right'"
              :aria-expanded="expanded[rIndex] ? 'true' : 'false'"
              :aria-label="
                (expanded[rIndex] ? 'Свернуть' : 'Развернуть') +
                ' вопросы раунда ' +
                roundTitle(round, rIndex)
              "
              @click="toggleRound(rIndex)"
            >
              {{ column.label }}
            </b-button>
          </template>

          <template #default="{ row }">
            {{ roundTotal(row, rIndex) }}
          </template>
        </b-table-column>

        <b-table-column
          v-for="(question, qIndex) in round.questions"
          :key="'question-' + rIndex + '-' + question.id"
          :custom-key="'question-' + rIndex + '-' + question.id"
          :label="'В' + (qIndex + 1)"
          :visible="expanded[rIndex]"
          :width="58"
          centered
        >
          <template #default="{ row }">
            {{ answerPoints(row, question.id) }}
          </template>
        </b-table-column>
      </template>

      <b-table-column
        label="Общий итог"
        :width="116"
        centered
        header-class="has-background-info-light has-text-weight-bold"
        cell-class="has-background-info-light has-text-weight-bold"
      >
        <template #default="{ row }">
          {{ overallTotal(row) }}
        </template>
      </b-table-column>
    </b-table>
  </div>
</template>

<script>
/**
 * Таблица результатов по раундам.
 *
 * Ожидаемый формат пропов:
 * team: { id, name, ... } — текущая команда (её строка подсвечивается).
 * rounds: [
 *   { id, name, questions: [{ id, text }] }
 * ]
 * results: [
 *   {
 *     team: { id, name, ... },
 *     answers: [{ questionId, answer, points }]
 *   }
 * ]
 */
export default {
  name: 'RoundsTable',

  props: {
    team: {
      type: Object,
      required: true,
    },
    results: {
      type: Array,
      required: true,
    },
    rounds: {
      type: Array,
      required: true,
    },
  },

  data() {
    return {
      expanded: this.rounds.map(() => false),
    }
  },

  computed: {
    allExpanded() {
      return (
        this.rounds.length > 0 &&
        this.rounds.every((round, index) => Boolean(this.expanded[index]))
      )
    },

    allCollapsed() {
      return this.rounds.every((round, index) => !this.expanded[index])
    },
  },

  methods: {
    roundTitle(round, index) {
      return round.name || round.title || `Раунд ${index + 1}`
    },

    isCurrentTeam(row) {
      if (!row.team || !this.team) return false

      if (row.team.id != null && this.team.id != null) {
        return String(row.team.id) === String(this.team.id)
      }

      return row.team.name === this.team.name
    },

    rowClass(row) {
      return {
        'is-current-team': this.isCurrentTeam(row),
      }
    },

    answerPoints(row, questionId) {
      const answers = row.answers || []
      const answer = answers.find(
        (item) => String(item.questionId) === String(questionId)
      )
      return answer ? Number(answer.points) || 0 : 0
    },

    toggleRound(index) {
      this.$set(this.expanded, index, !this.expanded[index])
    },

    expandAll() {
      this.rounds.forEach((round, index) => {
        this.$set(this.expanded, index, true)
      })
    },

    collapseAll() {
      this.rounds.forEach((round, index) => {
        this.$set(this.expanded, index, false)
      })
    },

    roundTotal(row, roundIndex) {
      const round = this.rounds[roundIndex]
      if (!round) return 0

      return round.questions.reduce(
        (sum, question) => sum + this.answerPoints(row, question.id),
        0
      )
    },

    overallTotal(row) {
      return this.rounds.reduce(
        (total, round, roundIndex) => total + this.roundTotal(row, roundIndex),
        0
      )
    },
  },
}
</script>

<style scoped>
.rounds-table ::v-deep .table > thead > tr > th.is-sticky {
  background-color: #ffffff;
}

.rounds-table ::v-deep .table > tbody > tr.is-current-team > td,
.rounds-table ::v-deep .table > tbody > tr.is-current-team > td.is-sticky {
  background-color: hsl(204, 86%, 96%);
}

.rounds-table
  ::v-deep
  .table.is-hoverable
  > tbody
  > tr:not(.is-selected):not(.is-current-team):hover
  > td.is-sticky {
  background-color: hsl(0, 0%, 98%);
}

.rounds-table ::v-deep .round-toggle.button {
  height: auto;
  padding: 0;
  border: 0;
  border-radius: 4px;
  background: transparent;
  box-shadow: none;
  color: inherit;
  font: inherit;
}

.rounds-table ::v-deep .round-toggle.button:hover,
.rounds-table ::v-deep .round-toggle.button:focus-visible {
  background: transparent;
  box-shadow: none;
  color: #7957d5;
}

.rounds-table ::v-deep .round-toggle.button:focus-visible {
  outline: 2px solid #7957d5;
  outline-offset: 2px;
}

.rounds-table ::v-deep .round-toggle.button:active {
  background: transparent;
  box-shadow: none;
}
</style>
