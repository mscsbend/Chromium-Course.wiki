> Using the `ProgressEvent` interface.  
> Change to use the HTML5 `progress` element

> shuffler.js  
```javascript
// Namespace
if(!NSMscsbend) {
  var NSMscsbend = {};
}

NSMscsbend.shuffler = function(spec) {
  var that = {
    spec: spec
  };

  var state = {
    running: false,
    totalExecuted: 0,
    sequence: [],
    sequenceIndex: 0,
    swapIndex: 0
  };

  var steps = spec.size + spec.swaps * 10;

  var pick = function() {
    var result = Math.floor(Math.random() * that.spec.size);
    return result;
  };

  var report = function(executed) {
    state.totalExecuted += executed;
    if(!(state.totalExecuted % Math.floor(steps/1000))) {
      var event = new ProgressEvent("progress",
      {
        lengthComputable: true,
        loaded: state.totalExecuted,
        total: steps
      });
      that.onprogress(event);
      return true;
    }
    return false;
  };

  that.execute = function() {
    state.running = true;

    while(state.sequenceIndex < that.spec.size) {
      state.sequence.push(state.sequenceIndex);
      state.sequenceIndex++;
      if(!(state.sequenceIndex % 10)) {
        if(report(10)) {
          state.timer = window.setTimeout(that.execute, 0);
          return;
        }
      }
    }

    state.swapIndex = state.swapIndex || 0;
    while(state.swapIndex < spec.swaps) {
      var firstIndex = pick(spec.size);
      var secondIndex = pick(spec.size);
      var first = state.sequence[firstIndex];
      var second = state.sequence[secondIndex];
      state.sequence[firstIndex] = second;
      state.sequence[secondIndex] = first;
      state.swapIndex++;
      if(report(10)) {
        state.timer = window.setTimeout(that.execute, 0);
        return;
      }
    }
    that.spec.complete(state);
  };

  that.cancel = function() {
    if(!state.running) return;
    state.running = false;
    if(state.timer) {
      window.clearTimeout(state.timer);
    }
  };

  var listeners = [];

  that.addEventListener = function(type, listener) {
    listeners.push({type: type, listener: listener});
  };

  that.removeEventListener = function(type, listener) {
    var remaining = listeners.filter(function(element) {
      return element.type === type && element.listener === listener;
    });
    return remaining;
  };

  that.onprogress = function(event) {
    listeners.forEach(function(element, index, array) {
      if(element.type === "progress") {
        element.listener(event);
      }
    });
  };

  return that;
};
```

> progress.js  
```javascript
// Namespace
if(!NSMscsbend) {
  var NSMscsbend = {};
}

NSMscsbend.progressBar = function(spec) {
  var that = {};

  var cleanup = function() {
    container.remove();
    spec.element.disabled = false;
  };

  spec.element.disabled = true;
  var container = document.createElement("div");
  container.style.width = "100%";
  var bar = document.createElement("div");
  bar.style.backgroundColor = "blue";
  bar.style.width = "0%";
  bar.innerHTML = "&nbsp;";
  container.appendChild(bar);
  var button = document.createElement("input");
  button.style.width = "8em";
  button.setAttribute("type", "button");
  button.setAttribute("value", "Cancel");
  button.addEventListener("click", function(event) {
    cleanup();
    oncancel();
  });
  container.appendChild(button);
  var sibling;
  if(sibling = spec.element.nextElementSibling) {
    document.insertBefore(container, sibling);
  } else {
    spec.element.parentNode.appendChild(container);
  }

  that.onprogress = function(event) {
    var percentage = event.loaded * 100 / event.total;
    bar.style.width = percentage + "%";
    if(percentage >= 100) {
      cleanup();
    }
  };

  var oncancel = function() {
    if(spec.cancel) {
      spec.cancel();
    }
  };

  return that;
};
```

> main.js  
```javascript
(function(){

  window.addEventListener("load", function(event) {
    var button = document.querySelector("#calculate");
    button.addEventListener("click", function(event) {
      var resultElement = document.querySelector("#result");
      var argument = {
        size: 10000,
        swaps: 100000,
        complete: function(state) {
          resultElement.innerText = state.sequence.slice(0, 10).join() + "...";
        }
      };
      var shuffler = NSMscsbend.shuffler(argument);

      var progressBar = NSMscsbend.progressBar({
        element: button,
        cancel: shuffler.cancel
      });

      shuffler.addEventListener("progress", progressBar.onprogress);

      shuffler.execute();
    });
  });

}());
```