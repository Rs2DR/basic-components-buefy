<template>
  <div class="results-table">
    <h2 v-if="title" class="title is-5 is-spaced mb-2">{{ title }}</h2>
    <p v-if="description" class="subtitle is-6 mb-3">{{ description }}</p>

    <b-table
      :data="rankedResults"
      custom-row-key="id"
      :row-class="rowClass"
      :mobile-cards="false"
      scrollable
      bordered
      striped
      hoverable
      narrowed
      @click="toggleRow"
    >
      <b-table-column field="number" label="№" :width="64" centered>
        <template #default="{ row }">
          {{ row.number }}
        </template>
      </b-table-column>

      <b-table-column field="team" label="Команда" :width="170">
        <template #default="{ row }">
          <strong>{{ row.team }}</strong>
        </template>
      </b-table-column>

      <b-table-column field="date" label="Дата проведения" :width="180">
        <template #default="{ row }">
          {{ row.date }}
        </template>
      </b-table-column>

      <b-table-column field="standings" label="Результаты">
        <template #default="{ row }">
          <b-table
            :data="visibleStandings(row)"
            :mobile-cards="false"
            narrowed
            bordered
            striped
            hoverable
          >
            <b-table-column field="place" label="Место" :width="76" centered>
              <template #default="{ row: entry }">
                <strong>{{ entry.place }}</strong>
              </template>
            </b-table-column>

            <b-table-column field="team" label="Команда">
              <template #default="{ row: entry }">
                {{ entry.team }}
                <b-tag v-if="entry.tied" type="is-light" size="is-small" class="ml-1">
                  ничья
                </b-tag>
              </template>
            </b-table-column>

            <b-table-column field="points" label="Очки" :width="84" numeric>
              <template #default="{ row: entry }">
                {{ entry.points }}
              </template>
            </b-table-column>
          </b-table>

          <p
            v-if="otherParticipants(row).length"
            class="is-size-7 has-text-grey mt-1 mb-0"
          >
            <b-icon :icon="expanded[row.id] ? 'chevron-up' : 'chevron-down'" size="is-small" />
            {{
              expanded[row.id]
                ? 'Свернуть список'
                : 'Ещё участников: ' + otherParticipants(row).length
            }}
          </p>
        </template>
      </b-table-column>
    </b-table>
  </div>
</template>

<script>
/**
 * Переиспользуемая таблица результатов игр.
 *
 * Ожидаемый формат элемента массива results:
 * {
 *   id: Number | String,
 *   number: Number,
 *   team: String,            // команда-победитель
 *   date: String,
 *   standings: [
 *     { team: String, points: Number }
 *   ]
 * }
 *
 * Места вычисляются по очкам автоматически. При равенстве очков команды
 * делят место, а следующее место пропускается: 1, 2, 2, 4, 5.
 */
export default {
  name: 'ResultsTable',

  props: {
    results: {
      type: Array,
      required: true,
    },
    title: {
      type: String,
      default: 'Таблица результатов',
    },
    description: {
      type: String,
      default:
        'Победитель, дата проведения и распределение мест. Сразу видны первые три места — нажмите на строку, чтобы увидеть всех участников.',
    },
  },

  data() {
    return {
      expanded: {},
    }
  },

  computed: {
    rankedResults() {
      return this.results.map((row) => ({
        ...row,
        standings: this.rankStandings(row.standings),
      }))
    },
  },

  methods: {
    rankStandings(standings) {
      const sorted = [...standings].sort((a, b) => b.points - a.points)
      let previousPoints = null
      let previousPlace = 0

      const ranked = sorted.map((entry, index) => {
        const place =
          index > 0 && entry.points === previousPoints ? previousPlace : index + 1

        previousPoints = entry.points
        previousPlace = place

        return { ...entry, place }
      })

      const placeCounts = ranked.reduce((counts, entry) => {
        counts[entry.place] = (counts[entry.place] || 0) + 1
        return counts
      }, {})

      return ranked.map((entry) => ({
        ...entry,
        tied: placeCounts[entry.place] > 1,
      }))
    },

    topThree(row) {
      return row.standings.filter((entry) => entry.place <= 3)
    },

    visibleStandings(row) {
      return this.expanded[row.id] ? row.standings : this.topThree(row)
    },

    otherParticipants(row) {
      return row.standings.filter((entry) => entry.place > 3)
    },

    rowClass(row) {
      return {
        'is-expandable': this.otherParticipants(row).length > 0,
      }
    },

    toggleRow(row) {
      if (!this.otherParticipants(row).length) return

      this.$set(this.expanded, row.id, !this.expanded[row.id])
    },
  },
}
</script>

<style scoped>
.results-table ::v-deep .table > tbody > tr.is-expandable {
  cursor: pointer;
}
</style>
