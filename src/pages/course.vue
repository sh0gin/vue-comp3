<script setup>
import {inject, onMounted, onUnmounted, ref, watch, watchEffect} from 'vue';
import {useRoute, useRouter} from 'vue-router';
import CourseModal from '../components/CourseModal.vue';

// это База
const apiUrl = inject('apiUrl');
const activeToken = inject('activeToken');
const userStatus = inject('userStatus');

// это База2
const route = useRoute()

// Это dragAndDrop
const offsetX = ref(0);
const offsetY = ref(0);
const isDragging = ref(false);
const startX = ref(0);
const startY = ref(0);
const initialOffsetX = ref(0);
const initialOffsetY = ref(0);


const activeDesk = ref(); // данные по Курсу
const id = ref(""); // по идее это можно убрать, так как как это просто route.params.id. Можно спросить
let loaderTrue = ref(false); // для лоадера
const elementCounter = ref(0) // Для генерации уникальных ID
const deskElements = ref({ // для всех элементов на странице
  "objects": []
})
// websocket
const socket = ref(); // для веб сокета
const messages = ref([]); // все сообщения для вебсокета


const filterChecked = ref(false); // check для фильтра

const editingElement = ref(null) //  элемент которые редактируется в данный момент. ВАЖНО

// Для изменения элемента
const paramElements = ref(false);
const valueElements = ref(false);


//DragAnDDrop DONE
const startDrag = (e) => {
  isDragging.value = true;
  startX.value = e.clientX;
  startY.value = e.clientY;
  initialOffsetX.value = offsetX.value;
  initialOffsetY.value = offsetY.value;
};
//DragAnDDrop DONE
const onDrag = (e) => {
  if (!isDragging.value) return;

  const dx = e.clientX - startX.value;
  const dy = e.clientY - startY.value;

  offsetX.value = initialOffsetX.value + dx;
  offsetY.value = initialOffsetY.value + dy;
};
//DragAnDDrop DONE
const stopDrag = () => {
  isDragging.value = false;
};

// Сохранение изменения элемента Ws
const saveElementChanges = async () => {
  const index = deskElements.value.objects.findIndex(el => el.id === editingElement.value.id)
  if (index !== -1) {
    editingElement.value.dateUpdated = new Date().toISOString()
    deskElements.value.objects[index] = {...editingElement.value};
    socket.value.send(JSON.stringify({
      "type": "element.update",
      "token": `${activeToken.value}`,
      "payload": {
        "course_id": editingElement.value.course_id,
        "id": editingElement.value.id,
        "content_url": editingElement.value.content_url,
        "file_url": editingElement.value.file_url,
        "x": editingElement.value.x,
        "y": editingElement.value.y,
        "styles": {
          "background": editingElement.value.styles.background,
          "borderColor": editingElement.value.styles.borderColor,
          "width": editingElement.value.styles.width,
          "height": editingElement.value.styles.height
        }
      }
    }))
  }
  editingElement.value = null
  paramElements.value = false

} // DONE

// Добавление элемента Ws // DONE
const addElem = async () => {
  // router.push('/element')
  elementCounter.value++;
  const newElement = {
    "payload": {
      'course_id': route.params.id,
      'title': `Элемент ${elementCounter.value}`,
      'content_url': "https://example.com/lesson1",
      "file_url": null,
      "x": Math.random() * 200 + 50,
      "y": Math.random() * 200 + 50,
      "styles": {
        "background": '#ffffff',
        "borderColor": '#333333',
        "width": 250,
        "height": 700
      }
    },
  };
  socket.value.send(JSON.stringify({
        "type": "element.create",
        "token": `${activeToken.value}`,
        "payload": newElement
      }
  ));

  deskElements.value.objects.push(newElement);
}

// Удаление элемента Ws // DONE
const removeElement = async (id, course_id) => {

  deskElements.value.objects = deskElements.value.objects.filter(el => el.id !== id);

  socket.value.send(JSON.stringify({
    "type": "element.delete",
    "token": `${activeToken.value}`,
    "payload": {
      "id": id,
      "course_id": course_id
    }
  }))


} 

// Видимость элемента. NODONE
const toggleVisibility = (element) => { 
  element.isVisible = !element.isVisible
  element.dateUpdated = new Date().toISOString()
  editingElement.value = element;
  saveElementChanges();

}

// Поиск доски и загрузка activeDesk и deskElements DONE
const findDesk = async () => {
  activeDesk.value = null;
  loaderTrue.value = true;
  try {
    const response = await fetch(`${apiUrl.value}api/courses/${id.value}`, {
      headers: {'Authorization': `Bearer ${activeToken.value}`}
    });
    const result = await response.json();
    activeDesk.value = result.data;

    result.data.coursesElement.forEach((el, index) => {
      el.styles = JSON.parse(el.styles);
    })

    deskElements.value.objects = result.data.coursesElement;
    loaderTrue.value = false;

  } catch (e) {
    console.log(e);
  } finally {
    loaderTrue.value = false;
  }
} 

// Для фильтрации
const filterForCheck = () => {
  if (filterChecked.value) {
    filterChecked.value = null;
  } else {
    filterChecked.value = '0 0 20px 8px rgba(0, 0, 0, 0.95)';
  }
}

// Для websocketa  // DONE
const connect = () => {
  socket.value = new WebSocket('ws://localhost:8080'); // Замени на свой URL

  socket.value.onopen = () => {
    console.log('Соединение установлено');
  };

  socket.value.onmessage = (event) => {
    const data = JSON.parse(event.data);
    messages.value.push(data);
  };

  socket.value.onclose = () => {
    console.log('Соединение закрыто');
  };

  socket.value.onerror = (error) => {
    console.error('Ошибка WebSocket:', error);
  };
};

// изменение публичности доски // DONE
const tooglePublic = async () => {
  try {
    const response = await fetch(`${apiUrl.value}api/courses/${activeDesk.value.course.id}`, {
      'method': 'PATCH',
      headers: {
        'Authorization': `Bearer ${activeToken.value}`,
        "Content-Type": "application/json",
      },
      body: JSON.stringify({
        is_public: !activeDesk.value.course.is_public ? 1 : 0
      })
    });

    const result = await response.json();
    if (result.code == 200) {
      activeDesk.value.course.is_public = !activeDesk.value.course.is_public
    }
  } catch (e) {
    console.log(e)
  }
} 

 // обновление элемента 
const updateElem = async (name, value) => {
  if (editingElement.value[name]) {
    editingElement.value[name] = value;
  } else {
    editingElement.value.styles[name] = value;
  }
  saveElementChanges();
}

// обновление элемента 

const onEdit = async (element, name) => {
  editingElement.value = {...element}
  const index0 = deskElements.value.objects.findIndex(el => el.id === element.id)
  valueElements.value = deskElements.value.objects[index0][name];
  paramElements.value = name;
}

// обновление элемента 
const onEditStyle = async (element, name) => {
  editingElement.value = {...element}
  const index0 = deskElements.value.objects.findIndex(el => el.id === element.id)
  valueElements.value = deskElements.value.objects[index0].styles[name];
  paramElements.value = name;
}

// Просмотр или нет элемента
const Viewed = async (id) => {
  try {
    const response = await fetch(`${apiUrl.value}api/courses/element/${id}/viewed`, {
      method: 'POST',
      headers: {
        'Authorization': `Bearer ${activeToken.value}`,
        "Content-Type": "application/json"
      },
    })
    const result = await response.json();
  } catch (e) {
    console.log(e)
  }
}

// onMounted обязательно
onMounted(async () => {
  connect();
  if (route.params.id) {
    id.value = route.params.id;
    await findDesk();
  }; 
})

// onUnmounted обязательно
onUnmounted(() => {
  if (socket.value) {
    socket.value.close();
  }
});


</script>

<template>
  <CourseModal
      v-if="paramElements"
      @cancel="paramElements=false"
      :is_update="true"
      :paramElements="paramElements"
      :valueElements="valueElements"
      @updateElem="updateElem"
  ></CourseModal>
  <header>
    <h1>Просмотр доски</h1>
  </header>
  <main class="main-layout">

    <!-- loader -->
    <div v-show="loaderTrue" class="loader">
      <div class="spinner"></div>
      <p>Загрузка...</p>
    </div>

    <!-- Блоки слева -->
    <aside class="side-blocks">

      <!-- информация о доске -->
      <div class="board-info" v-if="activeDesk && userStatus == 'admin'">
        <h3>Информация о доске</h3>
        <p>
          <strong>Название:</strong>
          <span>{{ activeDesk?.course.title || 'Без названия' }}</span>
        </p>
        <button class="black" @click="tooglePublic">
          {{ activeDesk?.course.is_public ? 'Сделать приватной' : 'Сделать публичной' }}
        </button>
      </div>
      
      <!-- админ панель -->
      <div class="tools-panel" v-show="userStatus == 'admin'">
        <h3>Инструменты</h3>
        <button class="black" @click="addElem">Добавить элемент курса</button>
      </div>

      <!-- фильтрация -->
      <div class="tools-panel">
        <h3>Фильтрация</h3>
        <button @click="filterForCheck" :class="{'backgroundBlue' : filterChecked, 'black' : true}">Выделить
          непросмотренные
        </button>
      </div>
    </aside>

    <!-- // доска -->
    <div class="desk"
         @mousedown="startDrag"
         @mousemove="onDrag"
         @mouseup="stopDrag"
         @mouseleave="stopDrag">
      <div class="canvas-content"
           :style="{ transform: `translate(${offsetX}px, ${offsetY}px)` }">
        <div
            v-for="(element, key) in deskElements.objects"
            :key
            class="course-element showed"
            :style="{
                    width: element.styles.width + 'px',
                    height: element.styles.height + 'px',
                    left: element.x + 'px',
                    top: element.y + 'px',
                    backgroundColor: element.styles.background,
                    borderColor: element.styles.borderColor,
                    boxShadow: !element.is_viewed ? filterChecked : 'none',

                }">
          <div class="element-header">
            <span>{{ element.id }}</span>
            <div class="two-but">
              <!--                            <button-->
              <!--                                class="close-btn"-->
              <!--                                @click.stop="toggleVisibility(element)"-->
              <!--                                :class="{ 'hidden': !element.isVisible }"-->
              <!--                            >-->
              <!--                              {{ element.isVisible ? '👁' : '🙈' }}-->
              <!--                            </button>-->
              <!--              <button class="close-btn" @click.stop="toogleEditModal(element)">✎</button>-->
              <button class="close-btn" @click.stop="removeElement(element.id, element.course_id)">×
              </button>
            </div>
          </div>
          <div class="element-content">
            <!-- Название -->
            <div class="field-row">
              <h4>{{ element.title || 'Без названия' }}</h4>
              <button v-show="userStatus == 'admin'" class="edit-icon-btn" @click="onEdit(element, 'title')"
                      aria-label="Редактировать название">✏️
              </button>
            </div>

            <!-- Основной контент -->
            <div v-if="element.content_url" class="field-row">

              <a :href="element.content_url" target="_blank">Основной контент</a>
              <button class="edit-icon-btn" @click="onEdit(element, 'content_url')" v-show="userStatus == 'admin'"
                      aria-label="Редактировать ссылку">
                ✏️
              </button>
            </div>

            <!-- Файл -->
            <div class="field-row">
              <a :href="element.file_url" target="_blank">Файл</a>
              <button class="edit-icon-btn" @click="onEdit(element, 'file_url')" v-show="userStatus == 'admin'"
                      aria-label="Редактировать файл">✏️
              </button>
            </div>

            <!-- Дата обновления -->
            <div class="field-row">
              <span>Обновлено: {{ element.updated_at }}</span>
              <!-- Дату обычно не редактируют — карандашик не добавляем -->
            </div>
            
            <!-- Чекбокс "Просмотрено" -->
            <div class="checkbox field-row">
              <label style="display: flex; align-items: center; gap: 6px;">
                <input type="checkbox" @click="Viewed(element.id)" :checked="element.is_viewed"/>
                Просмотрено
              </label>
              <!-- Чекбокс интерактивен сам по себе — карандашик не нужен -->
            </div>
            <hr class="divider"/>

            <!-- === Поля стилей === -->
            <div class="field-row" v-show="userStatus == 'admin'">
              <span>Сдвиг по x: {{ element.x }}px</span>
              <button class="edit-icon-btn" @click="onEdit(element, 'x')" aria-label="Редактировать ширину">
                ✏️
              </button>
            </div>

            <div class="field-row" v-show="userStatus == 'admin'">
              <span>Сдвиг по y: {{ element.y }}px</span>
              <button class="edit-icon-btn" @click="onEdit(element, 'y')" aria-label="Редактировать ширину">
                ✏️
              </button>
            </div>

            <div class="field-row" v-show="userStatus == 'admin'">
              <span>Ширина: {{ element.styles.width }}px</span>
              <button class="edit-icon-btn" @click="onEditStyle(element, 'width')" aria-label="Редактировать ширину">
                ✏️
              </button>
            </div>

            <div class="field-row" v-show="userStatus == 'admin'">
              <span>Высота: {{ element.styles.height }}px</span>
              <button class="edit-icon-btn" @click="onEditStyle(element, 'height')" aria-label="Редактировать высоту">
                ✏️
              </button>
            </div>

            <div class="field-row color-field" v-show="userStatus == 'admin'">
              <span>Цвет фона:</span>
              <span
                  class="color-preview"
                  :style="{ backgroundColor: element.styles.background }"
              ></span>
              <button class="edit-icon-btn" @click="onEditStyle(element, 'background')"
                      aria-label="Редактировать цвет фона">✏️
              </button>
            </div>

            <div class="field-row color-field" v-show="userStatus == 'admin'">
              <span>Цвет границы:</span>
              <span
                  class="color-preview"
                  :style="{ backgroundColor: element.styles.borderColor }"
              ></span>
              <button class="edit-icon-btn" @click="onEditStyle(element, 'borderColor')"
                      aria-label="Редактировать цвет границы">✏️
              </button>
            </div>
          </div>
        </div>


      </div>

    </div>

  </main>
</template>


<style scoped>
.backgroundBlue {
  background-color: lightblue !important;
}

.divider {
  margin: 16px 0;
  border: 0;
  border-top: 1px dashed #ccc;
}

/* Поля цвета */
.color-field {
  gap: 8px;
}

.color-preview {
  display: inline-block;
  width: 20px;
  height: 20px;
  border: 1px solid #aaa;
  border-radius: 3px;
  flex-shrink: 0;
}

.element-content {
  padding: 16px;
  border-radius: 8px;
  font-size: 14px;
}

.field-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 10px;
  gap: 12px;
}

.field-row h4 {
  margin: 0;
  flex: 1;
  overflow: hidden;
  text-overflow: ellipsis;
}

.field-row a,
.field-row span {
  flex: 1;
  overflow: hidden;
  text-overflow: ellipsis;
  color: #007bff;
  text-decoration: none;
}

.field-row a:hover {
  text-decoration: underline;
}

.edit-icon-btn {
  background: none;
  border: none;
  font-size: 16px;
  cursor: pointer;
  opacity: 0.6;
  padding: 2px;
  flex-shrink: 0;
  width: 20px;
  height: 20px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.edit-icon-btn:hover {
  opacity: 1;
  background: rgba(0, 0, 0, 0.05);
  border-radius: 4px;
}

/* Чекбокс */
.checkbox {
  margin-top: 8px;
}

.desk {
  width: 1600px;
  height: 900px;
  border: 1px dashed gray;
  position: relative;
  left: -270px;
  overflow: hidden;
  cursor: grab;
}

.desk:active {
  cursor: grabbing;
}

.canvas-content {
  position: relative;
  width: 1600px; /* Пример большого холста */
  height: 900px;
}

.edit-modal-overlay {
  position: fixed;
  top: 0; left: 0; right: 0; bottom: 0;
  background: rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
}

.edit-modal {
  background: white;
  padding: 20px;
  border-radius: 8px;
  width: 400px;
  max-height: 80vh;
  overflow-y: auto;
}

.edit-form input,
.edit-form textarea {
  width: 100%;
  margin: 5px 0;
  padding: 8px;
}

.edit-form button {
  margin: 5px;
  padding: 8px 16px;
}

.two-but {
  display: flex;
  gap: 15px;
}

.checkbox {
  display: flex;
  justify-content: center;
  align-content: center;
}

.element-content {
  padding: 15px;
  flex: 1;
  min-height: 100px;
  display: flex;
  justify-content: start;
  align-items: center;
  flex-direction: column;
  gap: 7px;
}

.element-header {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  padding: 10px 15px;
  border-radius: 8px 8px 0 0;
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-weight: bold;
}

.close-btn {
  background: rgba(255, 255, 255, 0.3);
  border: none;
  color: white;
  width: 24px;
  height: 24px;
  border-radius: 50%;
  cursor: pointer;
  font-size: 18px;
  line-height: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.3s;
}

.close-btn:hover {
  background: rgba(255, 255, 255, 0.5);
  transform: rotate(90deg);
}

.course-element {
  position: absolute;
  background-color: white;
  border: 2px solid #333;
  border-radius: 8px;
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
  transition: all 0.3s ease;
  cursor: move;
  display: flex;
  flex-direction: column;
  justify-content: start;
  align-content: start;
}

.course-element:hover {
  box-shadow: 0 6px 12px rgba(0, 0, 0, 0.2);
  transform: scale(1.01);
}

.black {
  color: black;
}

.main-layout {
  display: flex;
  flex-direction: column;
  height: 100vh;
  padding: 20px;
  box-sizing: border-box;
}

form {
  background: white;
  padding: 20px;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  margin-bottom: 20px;
  z-index: 10;
}

.side-blocks {
  display: flex;
  flex-direction: column;
  gap: 20px;
  width: 250px;
  position: fixed;
  left: 20px;
  top: 50px;
  z-index: 5;
}

.board-info,
.tools-panel {
  padding: 15px;
  border: 1px solid #ddd;
  border-radius: 8px;
  background: white;
  width: 250px;
}

.tools-panel button,
.board-info button {
  width: 100%;
  margin-bottom: 10px;
  padding: 8px;
  cursor: pointer;
  border: 1px solid #ccc;
  border-radius: 4px;
  background: #f9f9f9;
}

.canvas-container {
  flex: 1;
  /* margin-left: 290px; */
  margin-top: 20px;
  overflow: hidden;
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  background: #fff;
  width: 100vh;
}

.canvas-wrapper {
  display: inline-block;
  background: #fafafa;
  border: 2px dashed #ccc;
}

.canvas {
  width: 1600px;
  height: 900px;
  background: #fafafa;
  display: block;
}

.loader {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  height: 100vh;
  background: rgba(255, 255, 255, 0.8);
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  z-index: 1000;
}

.spinner {
  width: 50px;
  height: 50px;
  border: 5px solid #f3f3f3;
  border-top: 5px solid #3498db;
  border-radius: 50%;
  animation: spin 1s linear infinite;
}

@keyframes spin {
  0% {
    transform: rotate(0deg);
  }

  100% {
    transform: rotate(360deg);
  }
}
</style>