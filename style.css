function sendMessage() {

    let inputField = document.getElementById("userInput");
    let userText = inputField.value.trim();

    if (userText === "") return;

    let chatBox = document.getElementById("chat-box");

    chatBox.innerHTML += `
        <div class="user-message">
            ${userText}
        </div>
    `;

    let response = "";

    let text = userText.toLowerCase();

    if (text.includes("exam")) {
        response = "The semester exams will begin next month. Please check the official notice board for exact dates.";
    }
    else if (text.includes("timetable")) {
        response = "Your timetable is available on the student portal under the Academics section.";
    }
    else if (text.includes("attendance")) {
        response = "Students must maintain at least 75% attendance to be eligible for examinations.";
    }
    else if (text.includes("event")) {
        response = "Upcoming events include Technical Fest, Cultural Day, and Sports Week.";
    }
    else if (text.includes("department")) {
        response = "Our college offers Computer Engineering, IT, AI & DS, Mechanical, Civil, and Electronics departments.";
    }
    else if (text.includes("hello") || text.includes("hi")) {
        response = "Hello! How can I help you today?";
    }
    else {
        response = "Sorry, I didn't understand your query. Please ask about exams, timetable, attendance, events, or departments.";
    }

    setTimeout(() => {
        chatBox.innerHTML += `
            <div class="bot-message">
                ${response}
            </div>
        `;
        chatBox.scrollTop = chatBox.scrollHeight;
    }, 500);

    inputField.value = "";
}