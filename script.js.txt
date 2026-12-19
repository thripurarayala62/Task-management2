
let tasks = JSON.parse(localStorage.getItem("tasks")) || [];

function saveTasks() {
    localStorage.setItem("tasks", JSON.stringify(tasks));
}

function addTask() {
    let input = document.getElementById("taskInput");
    let value = input.value.trim();

    if (value === "") {
        alert("Please enter a task!");
        return;
    }

    tasks.push({
        text: value,
        completed: false
    });

    input.value = "";
    saveTasks();
    displayTasks();
}

function displayTasks(filter = "all") {
    let list = document.getElementById("taskList");
    list.innerHTML = "";

    tasks.forEach((task, index) => {
        if (filter === "active" && task.completed) return;
        if (filter === "done" && !task.completed) return;

        let li = document.createElement("li");

        let span = document.createElement("span");
        span.textContent = task.text;

        if (task.completed) {
            span.classList.add("completed");
        }

        span.onclick = () => {
            tasks[index].completed = !tasks[index].completed;
            saveTasks();
            displayTasks(filter);
        };

        let del = document.createElement("button");
        del.textContent = "Delete";

        del.onclick = () => {
            tasks.splice(index, 1);
            saveTasks();
            displayTasks(filter);
        };

        li.appendChild(span);
        li.appendChild(del);
        list.appendChild(li);
    });
}

function filterTasks(type) {
    displayTasks(type);
}

displayTasks();
