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
      :data="teams"
      custom-row-key="id"
      :mobile-cards="false"
      scrollable
      bordered
      striped
      hoverable
      narrowed
    >
      <b-table-column field="name" label="Команда" sticky :width="160">
        <template #default="{ row }">
          <strong>{{ row.name }}</strong>
        </template>
      </b-table-column>

      <template v-for="(round, rIndex) in rounds">
        <b-table-column
          :key="'round-total-' + rIndex"
          :custom-key="'round-total-' + rIndex"
          :label="round + ' · Итог'"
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
                (expanded[rIndex] ? 'Свернуть' : 'Развернуть') + ' вопросы раунда ' + round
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
          v-for="qIndex in questionCount"
          :key="'question-' + rIndex + '-' + qIndex"
          :custom-key="'question-' + rIndex + '-' + qIndex"
          :label="'В' + qIndex"
          :visible="expanded[rIndex]"
          :width="58"
          centered
        >
          <template #default="{ row }">
            {{ row.scores[rIndex][qIndex - 1] }}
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
export default {
  name: 'RoundsTable',

  data() {
    return {
      rounds: ['Раунд 1', 'Раунд 2', 'Раунд 3'],
      expanded: [false, false, false],
      questionCount: 10,
      teams: [
        {
          id: 1,
          name: '«Эврика»',
          scores: [
            [5, 4, 5, 3, 4, 5, 2, 5, 4, 5],
            [4, 5, 3, 5, 4, 4, 5, 3, 4, 5],
            [5, 5, 4, 4, 5, 3, 5, 4, 5, 4],
          ],
        },
        {
          id: 2,
          name: '«Квант»',
          scores: [
            [4, 5, 4, 4, 3, 5, 5, 2, 4, 3],
            [5, 3, 4, 5, 5, 4, 3, 5, 4, 4],
            [4, 4, 5, 3, 5, 4, 4, 5, 3, 5],
          ],
        },
        {
          id: 3,
          name: '«Логос»',
          scores: [
            [3, 4, 4, 5, 2, 4, 5, 4, 3, 4],
            [4, 4, 5, 2, 4, 3, 5, 4, 5, 3],
            [3, 5, 4, 4, 4, 5, 3, 4, 4, 5],
          ],
        },
        {
          id: 4,
          name: '«Импульс»',
          scores: [
            [5, 3, 4, 2, 5, 4, 4, 3, 5, 2],
            [3, 4, 5, 4, 3, 5, 2, 4, 4, 4],
            [4, 4, 3, 5, 4, 3, 4, 5, 4, 3],
          ],
        },
        {
          id: 5,
          name: '«Вектор»',
          scores: [
            [2, 4, 3, 4, 4, 3, 5, 4, 2, 3],
            [4, 3, 4, 3, 0, 4, 4, 2, 5, 4],
            [3, 4, 4, 3, 4, 4, 5, 3, 4, 4],
          ],
        },
      ],
    }
  },

  computed: {
    allExpanded() {
      return this.expanded.every(Boolean)
    },

    allCollapsed() {
      return this.expanded.every((isExpanded) => !isExpanded)
    },
  },

  methods: {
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

    roundTotal(team, roundIndex) {
      return team.scores[roundIndex].reduce((sum, score) => sum + score, 0)
    },

    overallTotal(team) {
      return team.scores.reduce(
        (total, roundScores) => total + roundScores.reduce((sum, score) => sum + score, 0),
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

.rounds-table ::v-deep .table.is-hoverable > tbody > tr:not(.is-selected):hover > td.is-sticky {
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
