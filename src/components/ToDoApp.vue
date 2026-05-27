<script>
export default {
    data() {
        return {
            todos: [

            ],
            newTodo: "",
            newDesc: "",
            newAuthor: "",
            isImportant: false,
            priority: 0,
        }
    },

    methods: {
        toggle(todo) {
          todo.isDone = !todo.isDone
        }, 
        add() {
            if(!this.newTodo) return ;

            if(this.isImportant || this.priority <= 0) {
              this.todos.unshift({
                title: this.newTodo,
                desc: this.newDesc,
                author: this.newAuthor,
                isDone: false
              })
            }
            else {
              this.todos.splice(this.priority, 0, {
                title: this.newTodo,
                desc: this.newDesc,
                author: this.newAuthor,
                isDone: false
            });
            }

            this.newTodo = '';
            this.newDesc = '';
            this.newAuthor = '';
        },
        remove(index) {
            this.todos.splice(index, 1);
        }
    }
}
</script>
<template>
    <div class="todo-list">
    <div class="input-group mb-3">
        <input v-model="newTodo" type="text" class="form-control" placeholder="Название плана" required>
        <input v-model="newDesc" type="text" class="form-control" placeholder="Описание плана">
        <input v-model="newAuthor" type="text" class="form-control" placeholder="Автор плана">
        <button @click="add" class="btn btn-outline-secondary" type="button">Добавить</button>
    </div>

    <div class="row mb-3 ms-1">
      <div class="form-check mb-3 col-auto">
        <input
          v-model="isImportant"
          class="form-check-input"
          type="checkbox"
          id="important"
        />
        <label class="form-check-label" for="important">Важная задача</label>
      </div>

    <div class="col-auto"  v-if="!isImportant">
        <label for="priority" class="form-label">Приоритет задачи</label>
        <input
          v-model="priority"
          type="number"
          class="form-control"
          id="priority"
          style="width: 85px"
          placeholder="от 0"
          min="0"
          max="100"
        />
      </div>
      </div>
        <ul class="list-group">
      <li
        v-for="(item, index) in todos"
        class="list-group-item"
        :class="{
          done: item.isDone,
        }"
      >
        <div class="input-group">
          <div class="input-group-text">
            <input
              v-model="item.isDone"
              class="form-check-input mt-0"
              type="checkbox"
            />
          </div>
          <span class="input-group-text todo-title" @click="toggle(item)">
            Название: {{ item.title }}
          </span>
          <span class="input-group-text todo-desc" @click="toggle(item)">
            Описание: {{item.desc}} 
          </span>
          <span class="input-group-text todo-author" @click="toggle(item)">
            Автор: {{item.author}} 
          </span>
          <button @click="remove(index)" class="btn btn-outline-secondary" type="button">
            X
          </button>
        </div>
      </li>
    </ul>
    </div>
</template>
<style>
.todo-list {
  margin: 20px;
}
.todo-title {
  flex: 1;
}
.input-group {
  cursor: pointer;
}
.done * {
  text-decoration: line-through;
}
</style>