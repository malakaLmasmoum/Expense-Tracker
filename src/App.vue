<template>
  <Header />
  <div class="container">
  <balance :total="+total"/>
  <IncomeExpenses :income="+income"
  :expenses="+expenses"/>
  <TransactionList :transactions="transactions"
  @transactionDeleted ="handleTransactionDeleted"/>
  <AddTransaction 
  @transactionSubmitted ="handleTransactionSubmitted"/>

  </div>
</template>

<script setup>
import Header from './components/Header.vue';
import Balance from './components/Balance.vue';
import IncomeExpenses from './components/IncomeExpenses.vue';
import TransactionList from './components/TransactionList.vue';
import AddTransaction from './components/AddTransaction.vue';
import { useToast } from 'vue-toastification';
import {ref,computed,onMounted } from 'vue'
const toast=useToast()
 const transactions = ref([]);
 onMounted(()=>{
  const savedTransactions=JSON.parse(localStorage.getItem('transactions'))
  if(savedTransactions){
    transactions.value=savedTransactions 
  }
 })
 //Get total
 const total =computed(() => {
  return transactions.value.reduce((acc,transaction) => {
    return acc+ transaction.amount;
  },0)
 })

 //Get income
  const income =computed(() => {
  return transactions.value
  .filter((transaction) => transaction.amount >0)
  .reduce((acc,transaction) => {
    return acc+ transaction.amount;
  },0)
  .toFixed(2)
 })

 //Get axpemses
  const expenses =computed(() => {
  return transactions.value
  .filter((transaction)=> transaction.amount<0)
  .reduce((acc,transaction) => {
    return acc+ transaction.amount;
  },0)
 })
 //Add transaction
 const handleTransactionSubmitted=(transactionData) =>{
  transactions.value.push({
    id:generateUniqueId(),
    text:transactionData.text,
    amount:transactionData.amount
  })
  saveTransactionstoLocalstorage()
  toast.success('Transaction added')
 }
 // generateUniqueId
 const generateUniqueId=()=>{
  return Math.floor(Math.random() *1000000)
 }
 //delete transaction
 const handleTransactionDeleted=(id) =>{
  transactions.value = transactions.value.filter(
    (transaction) => transaction.id !== id
  )
  saveTransactionstoLocalstorage()
  toast.success('Transaction deleted')
 }//save to localstorage
 const saveTransactionstoLocalstorage= () => {
  localStorage.setItem('transactions', JSON.stringify(transactions.value))
 }
</script>

