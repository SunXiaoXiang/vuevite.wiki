# ref

ref 接受一个内部值并返回一个响应式且可变的ref对象。ref对象仅有一个.value property,指向该内部值。 ref声明响应式数据，用于声明基本数据类型

当你在模板中使用了一个 ref，然后改变了这个 ref 的值时，Vue 会自动检测到这个变化，并且相应地更新 DOM。这是通过一个基于依赖追踪的响应式系统实现的。当一个组件首次渲染时，Vue 会追踪在渲染过程中使用的每一个 ref。然后，当一个 ref 被修改时，它会触发追踪它的组件的一次重新渲染。

另一个 ref 的好处是，与普通变量不同，你可以将 ref 传递给函数，同时保留对最新值和响应式连接的访问。当将复杂的逻辑重构为可重用的代码时，这将非常有用。

Ref 可以持有任何类型的值，包括深层嵌套的对象、数组或者 JavaScript 内置的数据结构，比如 Map。

Ref 会使它的值具有深层响应性。这意味着即使改变嵌套对象或数组时，变化也会被检测到。

```vue

<template>
  <button type="button" @click="count++">count is {{ count }}</button>
</template>

<script setup lang="ts">
import { ref } from 'vue'
const count = ref(0)
</script>

```

每点一次，count is 就会加1

```vue
<template>
  <button type="button" @click="count++">count is {{ count }}</button>
</template>

<script setup lang="ts">
import { ref,isRef } from 'vue'
const count = ref(0)
console.log(isRef(count))
</script>
```
isRef函数,判断是否是ref对象,按键盘的F12，在控制台会看到 true

```vue
<template>
  <button type="button" @click="count++">count is {{ count }}</button>
</template>

<script setup lang="ts">
import { ref } from 'vue'
const count = ref(0)
count.value = 5
console.log(count.value)
</script>
```
读取或更改ref对象的值需要加上value,按键盘的F12,会看到 true 5

```vue
<template>
  <span>{{Person.name}}</span>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import type { Ref } from 'vue' 
// 定义一个类型
type P = {
  name: string
}
const Person:Ref<P> = ref({name: '张三'})
</script>
```

```vue
<template>
  <span>{{Person.name}}</span>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import type { Ref } from 'vue' 
// 定义一个类型
type P = {
  name: string
}
const Person:Ref<P> = ref({name: '张三'})
</script>
```

可以使用ref的interface Ref 约束定义的对象,会看到 张三

```vue
<template>
  <span>{{Person.name}}</span>
</template>

<script setup lang="ts">
import { ref } from 'vue'
// 定义一个类型
type P = {
  name: string
}
const Person = ref<P>({name: '张三'})
</script>
```

ref可以定义一个泛型,约束里面定义的对象,会看到 张三

```vue
<template>
  <span>{{Person.name}}</span>
</template>

<script setup lang="ts">
import { ref } from 'vue'
const Person = ref({name: '张三'})
</script>
```

可以直接类型推导,会看到 张三

```vue
<template>
  <span ref="spanhello">hello</span>
</template>

<script setup lang="ts">
import { ref } from 'vue'
// spanhello需要和html中的ref属性一致
const spanhello = ref<HTMLSpanElement>()
// 读取dom节点的innerText，问号代表可以为空
console.log(spanhello.value?.innerText)
</script>
```

使用ref读取dom,在控制台看到 undefined，因为setup函数会在dom渲染之前执行。此时还没有dom元素.
要想读取到内容，应该在渲染dom元素之后读取元素内容。

```vue
<template>
  <span ref="spanhello">hello</span><br>
  <button @click="output">点击输出</button>
</template>

<script setup lang="ts">
import { ref } from 'vue'
// spanhello需要和html中的ref属性一致
const spanhello = ref<HTMLSpanElement>()
const output = ()=>{
  // 输出dom节点的innerText
  console.log(spanhello.value?.innerText)
}
</script>
```

点击按钮后，在控制台会看到 hello


# reactive 

ref和reactive都是将我们的变量变成响应式 reactive源码约束了我们的类型，用来绑定复杂数据类型如对象、数组，不可以绑定普通的数据类型。

ref 支持所有的类型，reactive引用类型 Array Object Map Set ref 取值 赋值 都需要加.value,reactive是不需要.value

```vue
<template>
    <div>
        姓名：{{Person.name}} <br>
        年龄: {{Person.age}} <br>
    </div>
</template>

<script setup lang='ts'>
import { reactive } from 'vue'

type P = {
  name: string, 
  age: number
}
// 用泛型或推导类型都ok
const Person = reactive<P>({name: '张三', age: 18})
</script>
```
会看到 姓名：张三 年龄: 18

reactive经常用来绑定一些表单数据，实现响应式，数据双向流动 reactive是一个proxy，不能直接赋值，直接赋值就不是proxy了，破坏了响应式 可以用push方法去添加数据。 把HelloWorld.vue内容清空，换成下面这些代码。
```vue
<template>
    <div>
        <ul v-for="item in list">
          <li>{{item}}</li>
        </ul>
        <button @click="add">添加</button>
    </div>
</template>

<script setup lang='ts'>
import { reactive } from 'vue'
let list = reactive<string[]>([])
const add = () => {
  list.push("hello")
}
</script>
```
直接赋值是不行的

```vue

<template>
    <div>
        <ul v-for="item in list">
          <li>{{item}}</li>
        </ul>
        <button @click="add">添加</button>
    </div>
</template>

<script setup lang='ts'>
import { reactive } from 'vue'
let list = reactive<string[]>([])
const add = () => {
  let res = ['hello', 'vue', 'reactive']
  // 直接赋值，页面是不会变化的
  list = res
}
</script>

```
使用解构是可以的

```vue
<template>
    <div>
        <ul v-for="item in list">
          <li>{{item}}</li>
        </ul>
        <button @click="add">添加</button>
    </div>
</template>

<script setup lang='ts'>
import { reactive } from 'vue'
let list = reactive<string[]>([])
const add = () => {
  let res = ['hello', 'vue', 'reactive']
  list.push(...res)
}
</script>
```

## reactive() API 局限性

有限的值类型：它只能用于对象类型 (对象、数组和如 Map、Set 这样的集合类型)。它不能持有如 string、number 或 boolean 这样的原始类型。

不能替换整个对象：由于 Vue 的响应式跟踪是通过属性访问实现的，因此我们必须始终保持对响应式对象的相同引用。这意味着我们不能轻易地“替换”响应式对象，因为这样的话与第一个引用的响应性连接将丢失。

对解构操作不友好：当我们将响应式对象的原始类型属性解构为本地变量时，或者将该属性传递给函数时，我们将丢失响应性连接。

由于这些限制，我们建议使用 ref() 作为声明响应式状态的主要 API。

# toRef

toRef: 将响应式对象的一个属性拿出来再做响应式 toRefs的应用,解构出来的属性和对象的属性一一对应 把HelloWorld.vue内容清空，换成下面这些代码。

```vue
<template>
    <div>
        {{name}}--{{age}}--{{hobby}}
        {{person.name}}--{{person.age}}--{{person.hobby}}
        <button @click="change1">更改1</button>
        <button @click="change2">更改2</button>
    </div>
</template>

<script setup lang='ts'>
import { toRef, reactive, toRefs } from 'vue'

let person = reactive({name: '张三', age: 20, hobby: 'football'})

//const hobby = toRef(person, 'hobby')
// 应用场景，解构出来赋给一个函数做为参数

// 解构出来的name和person.name的值一样，你变我也变
let {name, age, hobby} = toRefs(person)

const change1 = ()=>{
    person.name = '王五'
}
const change2 = ()=>{
  // 解构出来的属性要赋值须加上.value
  hobby.value = 'beauty'
}

</script>
```


# 计算属性

只有当计算属性中的参与变量任意一个发生变化时才会重新计算
```vue
<template>
  <h1>{{ count }}</h1>
  <h1>{{doubleCount}}</h1>
</template>

<script setup lang="ts">
import { ref,computed } from 'vue'
 // ref声明响应式数据，用于声明基本数据类型
  const count = ref(1)
  //computed获取双倍count' 
  const doubleCount =computed(()=>{
    return count.value*2
  })
</script>
```
会看到 1 2


# 列表渲染

我们可以使用 v-for 指令基于一个数组来渲染一个列表。v-for 指令的值需要使用 item in items 形式的特殊语法，其中 items 是源数据的数组，而 item 是迭代项的别名：

```vue
<template>
    <li v-for="item in items">
        {{ item.message }}
    </li>
</template>

<script setup lang='ts'>
    import { ref } from 'vue'
    const items = ref([{ message: 'Foo' }, { message: 'Bar' }])
</script>
```

会看到 Foo Bar

在 v-for 块中可以完整地访问父作用域内的属性和变量。v-for 也支持使用可选的第二个参数表示当前项的位置索引。

```vue
<template>
    <li v-for="(item, index) in items">
        {{ index }} - {{ item.message }}
    </li>
</template>

<script setup lang='ts'>
    import { ref } from 'vue'
    const items = ref([{ message: 'Foo' }, { message: 'Bar' }])
</script>
```
会看到 0 - Foo 1 - Bar

对于多层嵌套的 v-for，作用域的工作方式和函数的作用域很类似。每个 v-for 作用域都可以访问到父级作用域：
```vue
<li v-for="item in items">
  <span v-for="childItem in item.children">
    {{ item.message }} {{ childItem }}
  </span>
</li>
```
## v-for 与对象

你也可以使用 v-for 来遍历一个对象的所有属性。遍历的顺序会基于对该对象调用 Object.keys() 的返回值来决定。
```vue
<template>
    <ul>
        <li v-for="value in myObject">
            {{ value }}
        </li>
    </ul>
</template>

<script setup lang='ts'>
    import { reactive } from 'vue'
    const myObject = reactive({
    title: 'How to do lists in Vue',
    author: 'Jane Doe',
    publishedAt: '2016-04-10'
    })
</script>
```
会看到 How to do lists in Vue Jane Doe 2016-04-10

可以通过提供第二个参数表示属性名 (例如 key)：
```vue
<li v-for="(value, key) in myObject">
  {{ key }}: {{ value }}
</li>
```

第三个参数表示位置索引：
```vue
<li v-for="(value, key, index) in myObject">
  {{ index }}. {{ key }}: {{ value }}
</li>
```
同时使用 v-if 和 v-for 是不推荐的，因为这样二者的优先级不明显。

## 通过key管理状态

Vue 默认按照“就地更新”的策略来更新通过 v-for 渲染的元素列表。当数据项的顺序改变时，Vue 不会随之移动 DOM 元素的顺序，而是就地更新每个元素，确保它们在原本指定的索引位置上渲染。

默认模式是高效的，但只适用于列表渲染输出的结果不依赖子组件状态或者临时 DOM 状态 (例如表单输入值) 的情况。

为了给 Vue 一个提示，以便它可以跟踪每个节点的标识，从而重用和重新排序现有的元素，你需要为每个元素对应的块提供一个唯一的 key attribute：
```vue
<div v-for="item in items" :key="item.id">
  <!-- 内容 -->
</div>
```
推荐在任何可行的时候为 v-for 提供一个 key attribute，除非所迭代的 DOM 内容非常简单 (例如：不包含组件或有状态的 DOM 元素)，或者你想有意采用默认行为来提高性能。

key 绑定的值期望是一个基础类型的值，例如字符串或 number 类型。不要用对象作为 v-for 的 key。

## 数组变化侦测

Vue 能够侦听响应式数组的变更方法，并在它们被调用时触发相关的更新。 变更方法，顾名思义，就是会对调用它们的原数组进行变更。 这些变更方法包括： push() pop() shift() unshift() splice() sort() reverse()

相对地，也有一些不可变 (immutable) 方法，例如 filter()，concat() 和 slice()，这些都不会更改原数组，而总是返回一个新数组。当遇到的是非变更方法时，我们需要将旧的数组替换为新的。

有时，我们希望显示数组经过过滤或排序后的内容，而不实际变更或重置原始数据。在这种情况下，你可以创建返回已过滤或已排序数组的计算属性。

```vue
<template>
    <li v-for="n in evenNumbers">{{ n }}</li>
</template>

<script setup lang='ts'>
    import { ref, computed } from 'vue'
    const numbers = ref([1, 2, 3, 4, 5])
    const evenNumbers = computed(() => {
    return numbers.value.filter((n) => n % 2 === 0)
    })
</script>
```
会看到 2 4
在计算属性中使用 reverse() 和 sort() 的时候务必小心！这两个方法将变更原始数组，计算函数中不应该这么做。请在调用这些方法之前创建一个原数组的副本。

# 侦听

## watch 侦听器

watch需要侦听特定的数据源，并在单独的回调函数中执行一些事情 第一个参数监听源， 第二个参数回调函数callback(newVal, oldVal)， 第三个参数一个options配置项是一个对象{immediate:true,//是否立即调用一次 deep:true //是否开启深度监听 }

watch数据源发生改变，执行一个回调。 如果对象嵌套很多层,ref需要写deep:true才能监听到，而reactive不需要写都可以监听到
```vue
<template>
    <input type="text" v-model="message1"> <br>
    <input type="text" v-model="message2">
</template>

<script setup lang='ts'>
import { ref, watch } from 'vue'

let message1 = ref<string>('')
let message2 = ref('')
// watch侦听器
watch([message1, message2], (newVal, oldVal)=>{
  console.log('新的',newVal)
  console.log('旧的', oldVal)
})

</script>
```

## watchEffect 高级侦听器
watchEffect:立即执行传入的一个函数，同时响应式追踪其依赖，并在其依赖变更时重新运行该函数。 不需要指定特定的数据源。
```vue
<template>
    <input type="text" v-model="message1"> <br>
    <input type="text" v-model="message2">
</template>

<script setup lang='ts'>
import { ref, watchEffect } from 'vue'

let message1 = ref<string>('')
let message2 = ref('')

// 参数回调函数可以传一个参数，
// 这个参数是监听之前做的一些事。
watchEffect((beforeHandler)=>{
  // 可以监听到message1.value值的变化
  console.log(message1.value)
  beforeHandler(()=>{
    console.log('监听触发最先做的事情，每触发一次都执行一次')
  })
})

</script>
```
# 存储
## 安装pinia和pinia-use-persist
npm i pinia npm i pinia-use-persist

## main.ts中引入pinia，并开启持久化
```ts
import {createApp} from 'vue'
import App from './App.vue'
import {createPinia} from "pinia";
import {usePersist} from "pinia-use-persist";

const pinia = createPinia()
pinia.use(usePersist)

createApp(App).use(pinia).mount('#app')
```

## 创建src/store/文件夹下的index.ts

```ts
import {defineStore} from "pinia";

export const useLoginStore = defineStore('login',{
  state: ()=>{
    // 将初始化的变量或要用到的变量定义到这里
    return {
        logined: false,
        name: '张三',
    }
  },
  persist: {
    enabled: true,
    encryptionKey: 'letscode',
  },
  // 类似computed,修饰一些值，也是有缓存的
  getters: {

  },
  // methods,同步异步都可以做，提交state
  actions: {

  }
})
```

## 组件中使用

```ts
<template>
<el-button text>{{ loginstate.name }}</el-button>
</template>
<script lang="ts" setup>
import { useLoginStore } from "../store";
const loginstate = useLoginStore();
<script>
```
打开控制台的应用程序，找到Local Storage，可以查看到对应的存储加密 login U2FsdGVkX1+P/Fy0dLKP2m3nucZpM3XjxsuhuFdsy5ulIOuGoOIV+oJs/4fLfv2JCtKkz7sJshtyCpQvlrsOTw==
