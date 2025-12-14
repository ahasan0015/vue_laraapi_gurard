<template>
  <div class="register-container">
    <h2>Register</h2>

    <form>
      <div class="form-group">
        <label>Name</label>
        <input type="text" placeholder="Enter your name" />
      </div>

      <div class="form-group">
        <label>Email</label>
        <input type="email" placeholder="Enter your email" />
      </div>

      <div class="form-group">
        <label>Password</label>
        <input type="password" placeholder="Enter your password" />
      </div>

      <div class="form-group">
        <label>Confirm Password</label>
        <input type="password" placeholder="Confirm your password" />
      </div>

      <button type="button">Register</button>

      <p class="login-link">
        Already have an account?
        <router-link to="/login">Login</router-link>
      </p>
    </form>
  </div>
</template>

<style scoped>
.register-container {
  width: 380px;
  margin: 100px auto;
  padding: 25px;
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
  color: #fff;
  border: none;
  cursor: pointer;
}

button:hover {
  background: #369870;
}

.login-link {
  text-align: center;
  margin-top: 15px;
}
</style>
