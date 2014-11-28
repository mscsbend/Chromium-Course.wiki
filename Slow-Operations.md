> Rewrite this to use the HTML5 `progress` element and the `ProgressEvent` interface.  

```javascript
(function(){
  var progressBar = function(spec) {
    var cleanup = function() {
      container.remove();
      spec.element.disabled = false;
    }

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
      spec.operation.argument.cancel = true;
    });
    container.appendChild(button);
    var sibling;
    if(sibling = spec.element.nextElementSibling) {
      document.insertBefore(container, sibling);
    } else {
      spec.element.parentNode.appendChild(container);
    }

    spec.operation.argument.progress = function(percentage) {
      bar.style.width = percentage + "%";
      if(percentage >= 100) {
        cleanup();
      }
    }

    spec.operation.execute(spec.operation.argument);
  }

  var shuffle = function(spec) {
    if(spec.cancel) return;
    var steps = spec.size + spec.swaps * 10;
    var report = function(executed) {
      spec.state.totalExecuted += executed;
      if(!(spec.state.totalExecuted % Math.floor(steps/1000))) {
        if(spec.progress) {
          spec.progress(spec.state.totalExecuted*100/steps);
        }
        setTimeout(shuffle, 0, spec);
        return true;
      }
      return false;
    }

    var pick = function(size) {
      var result = Math.floor(Math.random() * size);
      return result;
    }

    if(!spec.state) {
      spec.state = {
        totalExecuted: 0,
        sequence: [],
        sequenceIndex: 0,
        swapIndex: 0
      };
    }
    var state = spec.state;

    while(state.sequenceIndex < spec.size) {
      state.sequence.push(state.sequenceIndex);
      state.sequenceIndex++;
      if(!(state.sequenceIndex % 10)) {
        if(report(10)) return;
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
      if(report(10)) return;
    }
    spec.complete(spec);
  }

  window.addEventListener("load", function(event) {
    var button = document.querySelector("#calculate");
    button.addEventListener("click", function(event) {
      var resultElement = document.querySelector("#result");
      var argument = {
        size: 10000,
        swaps: 100000,
        complete: function(spec) {
          resultElement.innerText = spec.state.sequence.slice(0, 10).join() + "...";
        }
      };
      var operation = {
        execute: shuffle,
        argument: argument
      };
      progressBar({
        element: button,
        result: resultElement,
        operation: operation
      });
    });
  });

}());
```