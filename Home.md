Welcome to the heatherEvan wiki!

//BACK END BUSINESS
function functionName(parameter) { //in roman numeral example it was "userInput"
var functionOutput = ""; // empty variable to hold output of function

for (var i = parameter; i > 0; i-=1000) { //parameter could be 0 | initializer, conditional, final expression
  if (parameter >= 1000){
    functionOutput += "M";
    parameter -= 1000;
    }
  }

  return functionOutput;
}




//FRONT END BUSINESS
$(document).ready(function() {
  $("form#romanNum").submit(function(event) {
    event.preventDefault();
    var parameter = parseInt($("input#romanNumeral").val());
    var output = functionName(parameter);

    $("#result").text(output);

  });
});
