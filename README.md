//quiz Game

// const questions = [          //creat a list/ array questions, each item in the list is an object 
//     {
//         question:"What is the capital of England?",//the question text
//         answers:["New York","London","Edinburgh","Paris"], //4 possible answers
//         correct: 1  // london is on index 1  which ans is correct
//     },
//     {
//         question:"What is the capital of Australia?",
//         answers:["New York","New Delhi","Berlin","Canberra"],
//         correct: 3  // Canberra is on index 3
//     },
//     {
//         question:"What is the capital of Brazil?",
//         answers:["Tokyo","Ottawa","Washington D.C","Brasilia"],
//         correct: 3  // Brasilia is on index 3
//     },
//     {
//         question:"What is the capital of France?",
//         answers:["Paris","London","Thimpu","Madrid"],
//         correct: 0  // Paris is on index 0
//     },
//     {
//         question:"What is the capital of India?",
//         answers:["Rome","New Delhi","Bangkok","Dhaka"],
//         correct: 1  // New Delhi is on index 1
//     },
//     {
//         question:"What is the capital of USA?",
//         answers:["Canberra","Beijing","Moscow","Washington D.C"],
//         correct: 3  // Washington D.C is on index 3
//     },
//     {
//         question:"What is the capital of China?",
//         answers:["Bangkok","Beijing","Kabul","Kathmandu"],
//         correct: 1  // Beijing  is on index 1
//     },
//     {
//         question:"What is the capital of Afghanistan?",
//         answers:["Kabul","Rome","Islamabad","Vienna"],
//         correct: 0  // Kabul is on index 0
//     },
//     {
//         question:"What is the capital of Ireland?",
//         answers:["Minsk","Vienna","Dublin","Sofia"],
//         correct: 2  // Dublin is on index 2
//     },
//     {
//         question:"What is the capital of Germany?",
//         answers:["Paris","Baku","Riga","Berlin"],
//         correct: 3  // Berlin is on index 3
//     }
// ];
// //state variables, keep track what is going on
// let score =0;// no of current answer so far, score is a variable and is set to 0, everytime we answer correct, score goes up

// // console.clear();   // remove old text
// console.log("A Simple Quiz \n");

// for (let i=0 ; i < questions.length ; i++)    // is the first question
// {
//     const item =questions[i];  //current question object and call it item 

//     //showing question no and text
//     console.log(`Question ${i + 1}: ${item.question}`); //print the guestion no and text

//     //showing all choices with no 0, 1,2,3   ,for each a simple way to loop through the answers
//     item.answers.forEach((answer,idx) =>{   //print all 4 answer with nos 0,1,2,3
//         console.log(`${idx}) ${answer}`);
//     });

//     //get playwers answer
//     let answer= -1; //no answer yet

//     //keep asking until a valid answer came
//     while (answer<0 || answer >=item.answers.length){

//         //ask the user prompt
//         const input = prompt(`Your Answer (0-${item.answers.length - 1}) for questions ${i+1}:`);
//         //convert text input to no
//         answer= Number(input);  // convert string into real no

//         //if input not a no shows wrong input
//         if(isNaN(answer) || answer < 0 || answer>=item.answers.length){
//             alert("Please enter a no between 0 and " +(item.answers.length - 1));
//         }
//     }
    //check if ans is correct  compare user choice with correct index if correct add point
//     if(answer ==item.correct){ 
//         console.log("Correct answer \n");
//         score++;

//     }else{
       //show correct answer // if wrong show correct answer
//         console.log(`wrong. correct was:${item.answers[item.correct]}\n`);
//     }
// }

// console.log("__________________");// print a line to separate question from final result
// console.log("Quiz Finished");
// console.log(`your score: 4{score}/${questions.length}`);
// console.log(`${Math.round(score /questions.length * 100)}% correct`);// calculate the percentage and prints

// //show popup user final result
// alert(`your score is:${score}/ \({questions.length}(\){Math.round(score /questions.length * 100)}%)`);
