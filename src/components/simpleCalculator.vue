<template>
  <div class="calculator">
    <div class="display">{{ display }}</div>

    <div class="buttons">
      <button @click="clear" class="btn clear">C</button>
      <button @click="deleteLast" class="btn delete">⌫</button>
      <button @click="append('/')" class="btn operator">/</button>
      <button @click="append('*')" class="btn operator">×</button>

      <button @click="append('7')" class="btn number">7</button>
      <button @click="append('8')" class="btn number">8</button>
      <button @click="append('9')" class="btn number">9</button>
      <button @click="append('-')" class="btn operator">-</button>

      <button @click="append('4')" class="btn number">4</button>
      <button @click="append('5')" class="btn number">5</button>
      <button @click="append('6')" class="btn number">6</button>
      <button @click="append('+')" class="btn operator">+</button>

      <button @click="append('1')" class="btn number">1</button>
      <button @click="append('2')" class="btn number">2</button>
      <button @click="append('3')" class="btn number">3</button>
      <button @click="calculate" class="btn equal" rowspan="2">=</button>

      <button @click="append('0')" class="btn number zero">0</button>
      <button @click="append('.')" class="btn number">.</button>
    </div>
  </div>
</template>

<script setup>
    import { ref } from 'vue'

const display = ref('0')


let currentInput = '0'
let previousInput = ''
let operator = null
let waitingForNewInput = false

const chooseOperator = (nextOperator) => {
  const inputValue = parseFloat(currentInput)

  if (operator && waitingForNewInput) {
    operator = nextOperator
    return
  }

  if (previousInput === '') {
    previousInput = inputValue
  } else if (operator) {
    const result = performCalculation()
    previousInput = result
    currentInput = String(result)
    display.value = String(result)
  }

  waitingForNewInput = true
  operator = nextOperator
}
    const appendOperator = (op) => {
  chooseOperator(op)
}
    const append = (value) => {
  if (value === '9+') {
    
    if (waitingForNewInput || currentInput === '0') {
      currentInput = '9+'
    } else {
      currentInput += '9+'
    }
    display.value = currentInput
    return
  }

  if (['+', '-', '*', '/'].includes(value)) {
    chooseOperator(value)
  } else {
    if (waitingForNewInput) {
      currentInput = '0'
      waitingForNewInput = false
    }

    if (value === '.') {
      if (currentInput.includes('.')) return
      currentInput = currentInput === '0' ? '0.' : currentInput + value
    } else {
      currentInput = currentInput === '0' ? value : currentInput + value
    }

    display.value = currentInput
  }
}
    const performCalculation = () => {
  let prev = parseFloat(previousInput)
  let current = parseFloat(currentInput)

  if (isNaN(prev) || isNaN(current)) return currentInput

  let result
  switch (operator) {
    case '+':
      result = prev + current
      break
    case '-':
      result = prev - current
      break
    case '*':
      result = prev * current
      break
    case '/':
      result = current === 0 ? 'Error' : prev / current
      break
    default:
      return current
  }

  return result
}

const calculate = () => {
  if (!operator || waitingForNewInput) return

  const result = performCalculation()

  display.value = String(result)
  currentInput = String(result)
  previousInput = ''
  operator = null
  waitingForNewInput = true
}

    const clear = () => {
  display.value = '0'
  currentInput = '0'
  previousInput = ''
  operator = null
  waitingForNewInput = false
}

    const deleteLast = () => {
  // Allow deletion even when waiting for new input
  if (waitingForNewInput) {
    waitingForNewInput = false
  }

  currentInput = currentInput.slice(0, -1)
  if (currentInput === '' || currentInput === '-') {
    currentInput = '0'
  }
  display.value = currentInput
}
</script>

<style scoped>
.calculator {
  max-width: 320px;
  margin: 50px auto;
  background: #fd2993; 
  border-radius: 20px;
  padding: 20px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.4);
}

.display {
  background: #000;
  color: white;
  font-size: 3rem;
  text-align: right;
  padding: 20px;
  border-radius: 10px;
  margin-bottom: 15px;
  min-height: 80px;
  display: flex;
  align-items: center;
  justify-content: flex-end;
  overflow: hidden;
}

.buttons {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 12px;
}

button {
  font-size: 1.8rem;
  padding: 20px;
  border: none;
  border-radius: 12px;
  cursor: pointer;
  transition: all 0.2s;
}

.btn {
  background: #ff1414;
  color: white;
}

.btn:hover {
  background: #444;
}

.number {
  background: #505050;
}

.number:hover {
  background: #606060;
}

.operator {
  background: #ff69b4; 
}

.operator:hover {
  background: #ff1493; 
}

.equal {
  background: #ff69b4; 
  grid-row: span 2;
}

.equal:hover {
  background: #ff1493; 
}

.clear {
  background: #ff69b4; 
}

.clear:hover {
  background: #ff1493;
}

.delete {
  background: #fcade0;
  color: black;
}

.delete:hover {
  background: #c0c0c0;
}

.zero {
  grid-column: span 2;
}
</style>