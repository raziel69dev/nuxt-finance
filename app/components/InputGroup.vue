<script setup lang="ts">
type OperationType = 'income' | 'expense';

interface Transaction {
    id: number;
    amount: number;
    type: OperationType;
    lastName: string;
}

const form = reactive({
    amount: 0,
    type: 'income' as OperationType,
    lastName: ''
});

const history = ref<Transaction[]>([]);

const addTransaction = () => {
    history.value.push({
        id: Date.now(),
        amount: form.amount,
        type: form.type,
        lastName: form.lastName
    });

    form.amount = 0;
    form.lastName = '';
}

const removeTransaction = (id: number) => {
    history.value = history.value.filter((x) => x.id !== id);
}

const totalBalance = computed(() => {
    return history.value.reduce((acc, cur) => {
        if (cur.type === 'income') {
            return acc + cur.amount;
        } else {
            return acc - cur.amount;
        }
    }, 0)
});

const incomes = computed(() => {
    return history.value.filter(item => item.type === 'income');
});
const expenses = computed(() => {
    return history.value.filter(item => item.type === 'expense');
});

onMounted(() => {
    const saved = localStorage.getItem('finance-tracker-data');

    if (saved) {
        history.value = JSON.parse(saved) as Transaction[];
    }
});

watch(history, (newVal) => {
    localStorage.setItem('finance-tracker-data', JSON.stringify(newVal));
}, { deep: true });
</script>

<template>
    <div class="container">
        <div class="card form-block">
            <div class="form-row">
                <label class="text">
                    Наименование
                    <input v-model="form.lastName" type="text" />
                </label>
                <label class="text">
                    Сумма
                    <input v-model="form.amount" type="number" />
                </label>


            </div>

            <div class="form-row">
                <label class="radio-label" :class="form.type === 'income' ? 'active' : ''" >
                    <input type="radio" v-model="form.type" value="income">
                    <span>Приход</span>
                </label>
                <label class="radio-label" :class="form.type === 'expense' ? 'active' : ''">
                    <input type="radio" v-model="form.type" value="expense">
                    <span>Расход</span>
                </label>
            </div>

            <button @click="addTransaction">Добавить запись</button>
        </div>

        <h2 class="total">Итого в кассе: {{ totalBalance }} руб.</h2>

        <div class="columns">

            <div class="column">
                <h3>Доходы</h3>
                <ul>
                    <li v-for="item in incomes" :key="item.id" class="list-item">
                        <p><b>{{ item.lastName }}</b> {{ item.amount }} руб.</p> <span @click="removeTransaction(item.id)">×</span>
                    </li>
                </ul>
                <p v-if="incomes.length === 0" class="empty">Нет приходов</p>
            </div>

            <div class="column">
                <h3 >Расходы</h3>
                <ul>
                    <li v-for="item in expenses" :key="item.id" class="list-item">
                        <p><b>{{ item.lastName }}</b> {{ item.amount }} руб.</p> <span @click="removeTransaction(item.id)">×</span>
                    </li>
                </ul>
                <p v-if="expenses.length === 0" class="empty">Нет расходов</p>
            </div>

        </div>
    </div>
</template>

<style scoped lang="scss">

.container {
  max-width: 600px;
  margin: 0 auto;
  color: #eeeeee;
  max-height: 100vh;
  overflow-y: auto;
  padding-bottom: 50px;
}
.card {
  padding: 20px;
  margin-bottom: 20px;
  border-radius: 20px;
  border: 1px solid rgba(255, 255, 255, 0.9);
  color: white;
  background: linear-gradient(
                  135deg,
                  rgba(255, 255, 255, 0.2) 0%,
                  rgba(255, 255, 255, 0.08) 50%,
                  rgba(255, 255, 255, 0.03) 100%
  );

  backdrop-filter: url(#glass);
  transition: all 0.8s cubic-bezier(0.175, 0.885, 0.55, 2.2);
 }
.form-row {
  display: flex;
  gap: 10px;
  margin-bottom: 10px;
}
label {
  color: #e1e1e1;
  &.text {
    width: 50%;

    input {
      color: #e1e1e1;
      padding: 8px;
      width: 100%;
      background: rgba(255, 255, 255, 0.23);
      border-radius: 16px;
      box-shadow: 0 4px 30px rgba(0, 0, 0, 0.1);
      backdrop-filter: blur(5.1px);
      -webkit-backdrop-filter: blur(5.1px);
      border: 1px solid rgba(255, 255, 255, 0.4);
    }
  }
}
.radio-label {
  color: white;
  background: rgba(255, 255, 255, 0.1);
  border-radius: 16px;
  box-shadow: 0 4px 30px rgba(0, 0, 0, 0.1);
  backdrop-filter: blur(5.1px);
  -webkit-backdrop-filter: blur(5.1px);
  border: 1px solid rgba(255, 255, 255, 0.4);
  width: 50%;
  padding: 3px 8px;
  opacity: .5;
  transition: all 0.8s cubic-bezier(0.175, 0.885, 0.55, 2.2);
  text-align: center;
  font-size: 14px;

  &.active {
    opacity: 1;
    border: 1px solid rgba(255, 255, 255, 0.8);
  }

  input {
    -webkit-appearance: none;
    -moz-appearance: none;
    -ms-appearance: none;
    -o-appearance: none;
    appearance: none;
  }


}
button {
  background: rgba(255, 255, 255, 0.15);
  border-radius: 16px;
  box-shadow: 0 4px 30px rgba(0, 0, 0, 0.1);
  backdrop-filter: blur(5.4px);
  -webkit-backdrop-filter: blur(5.4px);
  border: 1px solid rgba(255, 255, 255, 0.33);
  color: #e1e1e1;
  width: 100%;
  padding: 4px 8px;
}
button:hover { background: #555; }

.columns {
  display: flex;
  flex-direction: column;
  gap: 10px;

}
.column {
  padding: 10px;
  background: rgba(255, 255, 255, 0.15);
  border-radius: 16px;
  box-shadow: 0 4px 30px rgba(0, 0, 0, 0.1);
  backdrop-filter: blur(5.4px);
  -webkit-backdrop-filter: blur(5.4px);
  border: 1px solid rgba(255, 255, 255, 0.33);
  color: #e1e1e1;
}

.text-green { color: #b2ffb2; }
.text-red { color: #ffbdbd; }
.total { text-align: center; font-size: 24px; margin-bottom: 20px; }
.list-item { padding: 5px 0; list-style: none;
  display: flex; justify-content: space-between }
ul { padding: 0; }
.empty { color: #888; font-style: italic; font-size: 14px; }
.list-item span {
    width: 20px;
    height: 20px;
    background-color: #ee6262;
    color: white;
    display: flex; align-items: center;
    justify-content: center;
    border-radius: 20px;
    cursor: pointer;
}
</style>