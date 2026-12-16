<template>
  <div class="attendance-table">
    <h2 v-if="title" class="title is-5 is-spaced mb-2">{{ title }}</h2>
    <p v-if="description" class="subtitle is-6 mb-3">{{ description }}</p>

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
      <b-table-column field="name" label="Команда">
        <template #default="{ row }">
          <strong>{{ row.name }}</strong>
        </template>
      </b-table-column>

      <b-table-column field="captain" label="Капитан">
        <template #default="{ row }">
          {{ row.captain }}
        </template>
      </b-table-column>

      <b-table-column field="status" label="Статус" centered>
        <template #default="{ row }">
          <b-tag :type="row.status.type" rounded>
            <b-icon :icon="row.status.icon" size="is-small" />
            {{ row.status.text }}
          </b-tag>
        </template>
      </b-table-column>
    </b-table>
  </div>
</template>

<script>
/**
 * Переиспользуемая таблица присутствия команд.
 *
 * Ожидаемый формат элемента массива teams:
 * {
 *   id: Number | String,
 *   name: String,
 *   captain: String,
 *   status: { text: String, type: String, icon: String }
 * }
 */
export default {
  name: 'TeamsAttendance',

  props: {
    teams: {
      type: Array,
      required: true,
    },
    title: {
      type: String,
      default: 'Присутствие команд',
    },
    description: {
      type: String,
      default: '',
    },
  },
}
</script>

<style scoped>
.attendance-table ::v-deep .table {
  font-size: 0.875rem;
}
</style>
