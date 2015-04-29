{
  function makeInteger(o) {
    return parseInt(o.join(""), 10);
  }
}


start
    = line+

lineMatch
    = gp:gap ws* { return gp;}
    / element:element ws* { return element; }
    
line 
  = ws* ln:lineMatch+ nl* { return { type : "line", val : ln } ; }
  
gap 
    = int:integer { return { type : "gap", val : int }; }
    
element
    = wd:word { return { type : "element", val : wd }; }

punctuation
    = [,.!]    
    
word
    = str:[a-zA-Z_-]+ punctuation* { return str.join(""); }

integer 
  = digits:[0-9]+ { return makeInteger(digits); }
    
ws "whitespace" = [ \t]

nl "newline" = [\n\r]    

