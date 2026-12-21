<template>
  <div class="results-table">
    <h2 v-if="title" class="title is-5 is-spaced mb-2">{{ title }}</h2>
    <p v-if="description" class="subtitle is-6 mb-3">{{ description }}</p>

    <b-table
      class="results-table__main"
      :data="rankedResults"
      custom-row-key="id"
      detail-key="id"
      detailed
      :mobile-cards="false"
      scrollable
      bordered
      striped
      hoverable
      narrowed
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
            :data="[row]"
            :mobile-cards="false"
            narrowed
            bordered
            striped
            hoverable
          >
            <b-table-column
              v-for="entry in topThree(row)"
              :key="'place-' + entry.place + '-' + entry.team"
              :custom-key="'place-' + entry.place + '-' + entry.team"
              :label="entry.place + ' место'"
              centered
            >
              <template #default>
                <div class="has-text-weight-semibold">
                  {{ entry.team }}
                  <b-tag v-if="entry.tied" type="is-light" size="is-small" class="ml-1">
                    ничья
                  </b-tag>
                </div>
                <div class="is-size-7 has-text-grey">{{ entry.points }} очк.</div>
              </template>
            </b-table-column>
          </b-table>
        </template>
      </b-table-column>

      <template #detail="{ row }">
        <RoundsTable
          v-if="row.rounds && row.roundResults"
          :team="team || {}"
          :rounds="row.rounds"
          :results="row.roundResults"
        />

        <b-table
          v-else
          :data="row.standings"
          :mobile-cards="false"
          narrowed
          bordered
          striped
          hoverable
        >
          <b-table-column field="place" label="Место" :width="90" centered>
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

          <b-table-column field="points" label="Очки" :width="110" numeric>
            <template #default="{ row: entry }">
              {{ entry.points }}
            </template>
          </b-table-column>
        </b-table>
      </template>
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
 *   ],
 *   rounds: [...],          // необязательно: раунды турнира для details
 *   roundResults: [...]     // необязательно: результаты по вопросам для details
 * }
 *
 * Если у турнира есть rounds и roundResults, в details выводится полная
 * таблица раундов (RoundsTable). Иначе — итоговая таблица мест.
 *
 * Места вычисляются по очкам автоматически. При равенстве очков команды
 * делят место, а следующее место пропускается: 1, 2, 2, 4, 5.
 */
import RoundsTable from './RoundsTable.vue'

export default {
  name: 'ResultsTable',

  components: {
    RoundsTable,
  },

  props: {
    results: {
      type: Array,
      required: true,
    },
    team: {
      type: Object,
      default: null,
    },
    title: {
      type: String,
      default: 'Таблица результатов',
    },
    description: {
      type: String,
      default:
        'Победитель, дата проведения и первые три места. Нажмите на стрелку в строке, чтобы открыть турнирную таблицу со всеми раундами.',
    },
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
  },
}
</script>

<style scoped>
.results-table ::v-deep .results-table__main > .table-wrapper > table {
  table-layout: fixed;
  width: 100%;
  min-width: 880px;
}

.results-table ::v-deep .table > tbody > tr > td.chevron-cell > a {
  cursor: pointer;
}
</style>
