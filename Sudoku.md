```javascript
if(!NSMscsBend) {
  var NSMscsBend = {};
}

NSMscsBend.SudokuValidator = function(spec) {
  var that = {};
  
  var rows = function(board) {
    return spec.board;
  }(spec.board);
  
  var cols = function(board) {
    var result = [];
    var x;
    var y;
    for(x=0; x<board[0].length; x++) {
      result[x] = [];
      for(y=0; y<board.length; y++) {
        result[x][y] = board[y][x];
      }
    }
    return result;
  }(spec.board);
  
  var squares = function(board) {
    var result = [];
    var a;
    var b;
    var x;
    var y;
    for(a=0; a<3; a++) {
      for(b=0; b<3; b++) {
        result[a+b*3] = [];
        for(x=0; x<3; x++) {
          for(y=0; y<3; y++) {
            result[a+b*3][x+y*3] = board[a*3+x][b*3+y];
          }
        }
      }
    }
    return result;
  }(spec.board);

  var hasDuplicates = function(array) {
    var reduce = function(previousValue, currentValue, index, array) {
      if(currentValue > previousValue) {
        return currentValue;
      } else {
        return previousValue;
      }
    };
    var counter = [];
    var map = function(currentValue, index, array) {
      var count = counter[currentValue] || 0;
      count += 1;
      counter[currentValue] = count;
      return count;
    };
    var mapped = array.map(map);
    var reduced = mapped.reduce(reduce);
    return (reduced > 1);
  };
  
  that.isValid = function() {
    var all = [];
    var push = function(value, index, array) {
      all.push(value);
    }
    squares.forEach(push);
    rows.forEach(push);
    cols.forEach(push);
    return !all.some(hasDuplicates); 
  }();
  
  return that;
};

(function(){
  window.addEventListener("load", function() {
    var board = [
      [8, 3, 5, 4, 1, 6, 9, 2, 7],
      [2, 9, 6, 8, 5, 7, 4, 3, 1],
      [4, 1, 7, 2, 9, 3, 6, 5, 8],
      [5, 6, 9, 1, 3, 4, 7, 8, 2],
      [1, 2, 3, 6, 7, 8, 5, 4, 9],
      [7, 4, 8, 5, 2, 9, 1, 6, 3],
      [6, 5, 2, 7, 8, 1, 3, 9, 4],
      [9, 8, 1, 3, 4, 5, 2, 7, 6],
      [3, 7, 4, 9, 6, 2, 8, 1, 5],
    ];
    var validator = NSMscsBend.SudokuValidator({board: board});
    if(validator.isValid) {
      console.log("Valid");
    } else {
      console.log("Not valid");
    }
  });
}());
```