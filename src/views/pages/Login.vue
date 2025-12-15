<script setup>
import { api } from '@/config/api';
import { reactive, ref } from 'vue';
import { useRouter } from 'vue-router';
const router =useRouter();


  const user = ref({
    email: 'ahasanstu@gmail.com',
    password: ''
  });

 const  errorMsg = reactive({
    email: '',
    password: ''
  })
  function handleSubmit(){
    //  alert("Form Submitted");
    // console.log(user.value);
    api.post('login',user.value)
    .then(response =>{
      console.log('Login Successful', response.data);
      if(response.data.token){
        localStorage.setItem('token', response.data.token);
        router.push('/');
        // router.replace('/');
      }
    })
    .catch(error =>{
      console.log('Login Failed', error.response);
      if(error.response.status === 401){
        errorMsg.email = error.response.data.email[0];
      }else if(error.response.data.password){
        errorMsg.password = error.response.data.password[0];
      }
    });
    
  }
  function validation(){
    const regexEmail = /^[a-zA-Z0-9._]{2,65}@[a-zA-Z0-9._]{2,65}.[a-zA-Z]{2,5}$/
    if(user.value.email == ''){
      errorMsg.email = "Email is required";
    }else if (!regexEmail.test(user.value.email)){
      errorMsg.email = "Email is Invaild";
    }else {
      errorMsg.email ="";
    }
    if(user.value.password == ''){
      errorMsg.password = 'Password is required';
    }else{
      errorMsg.password = '';
    }
    if(errorMsg.email == '' && errorMsg.password == ''){
     
      handleSubmit();
    }
  }
</script>


<template>
  <div class="login-container">
    <h2>Login</h2>

    <form @submit.prevent="validation">
      <div class="form-group">
        <label>Email</label>
        <input type="text" v-model="user.email" placeholder="Enter your email" />
        <span class="text-danger">{{ errorMsg.email }}</span>
      </div>

      <div class="form-group">
        <label>Password</label>
        <input type="password"  v-model="user.password" placeholder="Enter your password" />
        <span class="text-danger">{{ errorMsg.password }}</span>
      </div>

      <button type="submit">Login</button>

      <p class="register-link">
        Don’t have an account?
        <router-link to="/register">Register</router-link>
      </p>
    </form>
  </div>
</template>

<style scoped>
.login-container {
  width: 350px;
  margin: 100px auto;
  padding: 20px;
  border: 1px solid #ddd;
  border-radius: 6px;
}

h2 {
  text-align: center;
  margin-bottom: 20px;
}

.form-group {
  margin-bottom: 15px;
}

label {
  display: block;
  margin-bottom: 5px;
}

input {
  width: 100%;
  padding: 8px;
  box-sizing: border-box;
}

button {
  width: 100%;
  padding: 10px;
  background: #42b983;
  color: white;
  border: none;
  cursor: pointer;
}

button:hover {
  background: #369870;
}

.register-link {
  text-align: center;
  margin-top: 15px;
}
</style>
