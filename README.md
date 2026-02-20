# first-weeks-of-Javascript
this is what i made the first 1/2 weeks in my javascript experience. (20/02/2026)
<img width="1868" height="841" alt="Screenshot_1" src="https://github.com/user-attachments/assets/3a0a1f9f-6c8a-44be-906e-939a82d73d9b" />

code:
<!DOCTYPE html>
<html>
    <head>
        <title>Shopping Cart</title>
        <style>
            body {
                font-family: Arial;
            }

            p {
                font-weight: bold;
            }

            .food-input {
                padding: 10px;
                background-color: rgb(225, 225, 225);
                border-radius: 10px;
                border: none;
                height: 25px;
                width: 200px;
                margin-top: 20px;
                font-weight: bold;
            }
            
            .submit-button {
                padding: 10px;
                background-color: rgba(155, 255, 155, 0.382);
                border-radius: 10px;
                border: none;
                cursor: pointer;
                height: 50px;
                width: 220px;
                font-weight: bold;
                margin: 10px;
            }

            .size2 {
                margin: -1px;
            }

            .amounth-button {
                border: none;
                border-radius: 10px;
                padding: 10px;
                height: 40px;
                width: 40px;
                cursor: pointer;
                font-weight: bold;
                margin-left: 10px;
            }

            div {
                width: 300px;
                height: 200px;
                margin-left: 20px;
            }

            .color2 {
                background-color: rgba(155, 255, 155, 0.748);
            }
        </style>
    </head>
    <body>
        <div>
            <input type="text" placeholder="Write a food." class="food-input">

            <p class="js-paragraph">
                Amounth: 1
                <button class="amounth-button" onclick="remove()">-</button>
                <button class="amounth-button" onclick="add()">+</button>
            </p>

            <button class="submit-button" onmouseenter="bigger()" onmouseleave="bigger()" onclick="bigger2(submitButton)">Submit (10$)</button>
        </div>

        <script>
            const input = document.querySelector(".food-input");
            const paragraph = document.querySelector(".js-paragraph");
            const submitButton = document.querySelector(".submit-button")
            let myArray = [];
            let number = 1;

            function updateParagraphAndPrice() {
                paragraph.innerHTML = " Amounth: "
                +number+" "
                +'<button class="amounth-button" onclick="remove()">-</button>'
                +'<button class="amounth-button" onclick="add()">+</button>'

                submitButton.innerHTML = "Submit ("+(number*10)+"$)"
            }

            function add() {
                number+=1;
                updateParagraphAndPrice();
            }

            function remove() {
                if (number > 1) {
                    number-=1;
                    updateParagraphAndPrice();
                }
            }

            function bigger() {
                if (submitButton.classList.contains("color2")) {
                    submitButton.classList.remove("color2")
                } else {
                    submitButton.classList.add("color2")
                }
            }

            function bigger2(element2=submitButton, classType) {
                if (element2 === null) {
                    let Button = document.querySelector(classType)
                    Button.classList.add("size2")
                    setTimeout(
                        ()=>{
                            Button.classList.remove("size2")
                        }
                        ,0.1*1000
                    )
                } else {
                    element2.classList.add("size2")
                    setTimeout(
                        ()=>{
                            element2.classList.remove("size2")
                        }
                        ,0.1*1000
                    )
                }
            }
        </script>
    </body>
</html>
