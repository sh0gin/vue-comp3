<script setup>
import {inject, onMounted, ref} from "vue";
import {a} from "vue-router/dist/devtools-EWN81iOl.mjs";

const input = ref("");
const input_error = ref("");
const apiUrl = inject("apiUrl");
const activeToken = inject("activeToken");
const emit = defineEmits(['cancel', 'updateElem']);

// const props = defineProps({
//   is_update: Boolean,
//   paramElements: [String, Boolean],
//   valueElements: String
// })

const props = defineProps([
  "is_update",
  "paramElements",
  "valueElements"
])

const intersection = () => {
  if (props.is_update) {
    emit("updateElem", `${props.paramElements}`, `${input.value}`);
  } else {
    create()
  }
}

const create = async () => {
  try {
    const response = await fetch(`${apiUrl.value}api/courses/new`, {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
        "Accept": "application/json",
        "Authorization": `Bearer ${activeToken.value}`,
      },
      body: JSON.stringify({
        title: input.value,
      })
    })

    const result = await response.json();
    if (result.code === 201) {
      emit('cancel')
    } else {
      input_error.value = result.data.errors.title[0]
    }

  } catch (error) {
    console.log(error)
  }
}

onMounted(() => {
  input.value = props.valueElements;
})

</script>

<template>
  <div>
    <div class="modal-overlay">
      <div class="modal-content">
        <h2>Создать курс</h2>
        <input
            v-model="input"
            :class="{'is-invalid': input_error}"
        />
        <span v-if="input_error" :class="{'red': input_error}">{{ input_error }}</span>
        <div class="modal-actions">
          <button class="btn-cancel" @click="emit('cancel')">Отмена</button>
          <button class="btn-create" @click="intersection">Сохранить</button>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.is-invalid {
  border: 1px solid red;
}

.red {
  color: red;
}

.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100vw;
  height: 100vh;
  background: rgba(0, 0, 0, 0.5);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 1000;
}

.modal-content {
  background: white;
  padding: 24px;
  border-radius: 8px;
  width: 90%;
  max-width: 400px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
}

.modal-content h2 {
  margin: 0 0 16px;
  font-size: 1.25rem;
  color: #333;
}

.input-field {
  width: 100%;
  padding: 10px 12px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 1rem;
  box-sizing: border-box;
}

.input-field:focus {
  outline: none;
  border-color: #007bff;
}

.modal-actions {
  display: flex;
  gap: 12px;
  margin-top: 20px;
  justify-content: flex-end;
}

.btn-cancel,
.btn-create {
  padding: 8px 16px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 1rem;
}

.btn-cancel {
  background: #f0f0f0;
  color: #333;
}

.btn-cancel:hover {
  background: #e0e0e0;
}

.btn-create {
  background: #007bff;
  color: white;
}

.btn-create:hover:not(:disabled) {
  background: #0056b3;
}

.btn-create:disabled {
  background: #ccc;
  cursor: not-allowed;
}
</style>