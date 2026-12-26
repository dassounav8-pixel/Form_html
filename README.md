# Form_html
Application form
<html>
<head>
  <title>FORM</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 24px;
    }

    form {
      max-width: 620px;
      display: grid;
      gap: 12px;
    }

    p {
      margin: 0;
      display: grid;
      grid-template-columns: 230px 1fr;
      align-items: center;
      gap: 12px;
    }

    input[type="text"],
    input[type="email"],
    input[type="password"],
    input[type="number"],
    input[type="date"],
    input[type="time"],
    input[type="week"],
    select {
      width: 100%;
      padding: 6px 8px;
      box-sizing: border-box;
    }

    .options {
      display: flex;
      flex-wrap: wrap;
      gap: 14px;
      align-items: center;
    }

    .options label {
      display: inline-flex;
      align-items: center;
      gap: 4px;
    }

    .buttons {
      display: flex;
      gap: 10px;
      margin-top: 8px;
    }
  </style>
</head>
<body>
  <form>
    <p><label for="na">Enter name</label> <input id="na" type="text" name="na"></p>
    <p><label for="email">Enter email</label> <input id="email" type="email" name="email"></p>
    <p><label for="pwd">Enter password</label> <input id="pwd" type="password" name="pwd"></p>
    <p><label for="mob">Enter mobile no</label> <input id="mob" type="number" name="mob"></p>

    <p>
      <span>Select your gender</span>
      <span class="options">
        <label><input type="radio" name="gen" value="male"> Male</label>
        <label><input type="radio" name="gen" value="female"> Female</label>
      </span>
    </p>

    <p>
      <span>Select your educational qualification</span>
      <span class="options">
        <label><input type="checkbox" name="qual" value="secondary"> Secondary</label>
        <label><input type="checkbox" name="qual" value="hs"> Higher secondary</label>
        <label><input type="checkbox" name="qual" value="graduate"> Graduate</label>
      </span>
    </p>

    <p>
      <label for="state">Select your state</label>
      <select id="state" name="state">
        <option>West Bengal</option>
        <option>Jharkhand</option>
        <option>Odisha</option>
      </select>
    </p>

    <p><label for="dob">Enter your DOB</label> <input id="dob" type="date" name="DOB"></p>
    <p><label for="t">Enter DOB time</label> <input id="t" type="time" name="t"></p>
    <p><label for="w">Enter DOB week</label> <input id="w" type="week" name="w"></p>
    <p><label for="col">Choose colour</label> <input id="col" type="color" name="col"></p>
    <p><label for="img">Select your image</label> <input id="img" type="file" name="img"></p>

    <div class="buttons">
      <input type="submit" value="SUBMIT">
      <input type="button" value="Click here">
      <input type="reset" value="CLEAR">
    </div>
  </form>
</body>
</html>
