<template>
  <div class="app">
    <h1>Список дел</h1>

    <section class="todo-list">
      <TaskItem
        v-for="item in todoList"
        :key="item.id"
        :task="item"
      />
    </section>
  </div>
</template>

<script>
import TaskItem from "./components/TaskItem.vue";

export default {
  name: "App",
  components: { TaskItem },
  data() {
    return {
      todoList: [
        { id: 1, title: "сходить в магазин", text: "бананчики" },
        { id: 2, title: "позвонить маме", text: "узнать как у нее дела" },
        { id: 3, title: "сделать дз", text: "vue компоненты и props" },
        { id: 4, title: "убраться", text: "пылесос" },
      ],
    };
  },
};
</script>

<style scoped>
.app {
  max-width: 500px;
  margin: 30px auto;
  padding: 16px;
  font-family: Arial, Helvetica, sans-serif;
  background-color: #fafafa;
  border-radius: 8px;
  box-shadow: 0 0 4px rgba(0,0,0,0.1);
}

h1 {
  text-align: center;
  margin-bottom: 18px;
  font-size: 26px;
}

.todo-list {
  display: flex;
  flex-direction: column;
  gap: 12px;
}
</style>
