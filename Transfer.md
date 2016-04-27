    var divisor = 0;
    function ma(pv, cv, ci, theQueue) {
    /*
      var multiplier = ci + 1;
      var ret = pv + cv * multiplier;
      var diff = ret - pv;
      console.log(ci + " : " + pv + " : " + cv + " >> "  + ret + " ("  + diff + ")");
    */
      weight = (ci + 1);
      divisor += weight;
      return pv + cv * weight;
    };

    function movingAverage (anArray, nextVal) {
      anArray.push(nextVal);
      anArray.shift();

      divisor = 0;
      result = anArray.reduce(ma, 0) / divisor;
      console.log("[0] = " + anArray[0] + "[9] = " + anArray[9] + " Weighted avg. = " + result);

    };

    var queue=[10, 9, 8, 7, 6, 5, 4, 3, 2, 1];

    divisor = 0;
    result = queue.reduce(ma, 0) / divisor;
    console.log("Weighted avg. = " + result);

    for ( var ii = 0  ;  ii < 10 ; ii++ ) {
      movingAverage (queue, 15)
    }


    var ii = 33;
    [3, 2, 1].reduce(function(pv, cv, ci, q) { var v = ci + ii; console.log(" v : " + v); return cv; });
