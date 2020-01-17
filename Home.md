Hier sollen einige Parameter für die OPT++-Optimizer näher erklärt werden. Die Seite ist als Ergänzung zur [offiziellen Dokumentation](https://software.sandia.gov/opt++/opt++2.4_doc/html/ControlParameters.html) vorgesehen. Manche Optionen sind auch nur in dieser Fork von OPT++ vorhanden, da sie zur Verwendung in [CAST](https://github.com/AKEngels/CAST) hinzugefügt wurden.

**setFTol / setGradTol / setStepTol** Einstellungen für Konvergenz 

Vergrößert man diese Werte, so wird die Konvergenz schneller erreicht. Für die Energie-Minimierung größerer Moleküle sind sie jedoch meist irrelevant, da die Optimierung selten konvergiert, sondern meist über minStep oder maxBacktrackIter abbricht.

**setMaxIter / setMaxFeval** maximale Anzahl an Iterationen bzw. Funktionsaufrufen 

Wenn Backtracks stattfinden, wird die zu minimierende Funktion nicht nur 1x pro Iteration aufgerufen, sondern zusätzlich noch je 1x pro Backtrack.

**setMaxStep** maximale Schrittlänge 

Um eine möglichst gute Optimierung zu erhalten, sollte man mit einer möglichst großen Schrittweite starten, da sie automatisch über Backtracks reduziert wird, wenn sie zu groß ist. Wird allerdings bereits von der ersten Iteration der Optimierung an gebacktrackt, kann die Rechenzeit signifikant verringert werden, wenn man hier eine kleinere Schrittweite wählt, da dann keine Backtracks nötig sind, wodurch die zu optimierende Funktion deutlich seltener aufgerufen werden muss.

**setMinStep** minimale Schrittlänge 

Wird beim Backtracken diese Schrittweite unterschritten, bricht die Optimierung ab. Da die Schrittweite mit jedem Backtrack halbiert wird, hängt die minimale Schrittlänge über die Formel 

minStep = maxStep * 0.5<sup>maxBacktrackIter</sup>  

direkt mit der maximalen Anzahl der Backtracks zusammen und kann daher, wenn letztere angegeben ist, auf 0.0 gesetzt werden.

**setLSTol** Linesearch-Toleranz 

Die Linesearch-Toleranz beeinflusst, ob ein Schritt akzeptiert wird oder gebacktrackt wird. Ist sie gleich 0.0, so wird jeder Schritt akzeptiert, wenn die Merit-Funktion für die neuen Koordinaten kleiner ist als die zuvor. Standardmäßig ist sie etwas größer als Null, sodass eine gewisse Differenz vorliegen muss. Man kann sie auch auf negative Werte setzen, dann ermöglicht man der Merit-Funktion während der Optimierung auch leicht zu steigen.

**setMaxBacktrackIter** maximale Anzahl an Backtracks pro Iteration 

Wird ein Iterationsschritt nicht akzeptiert, so wird gebacktrackt, d. h. die Schrittweite halbiert. Ist die hier gegebene Anzahl an Backtracks erreicht, wird die Optimierung abgebrochen. Die minimale Schrittweite kann über die bei minStep angegebene Gleichung berechnet werden.

**setConTol** Constraint-Toleranz

Auch bei einer starken Verkleinerung dieses Wertes entfernte sich in unseren Tests das System während der Optimierung vom Constraint. Bei einer Vergrößerung wurden die Abweichungen allerdings noch stärker.

**setMeritFcn** Merit-Funktion

Um zu bestimmen, ob ein Schritt akzeptiert wird, kommt eine Merit-Funktion zum Einsatz. Sinkt sie, wird der Schritt akzeptiert, ansonsten nicht (siehe auch Linesearch-Toleranz). Es stehen drei Merit-Funktionen zur Auswahl: NormFmu, Argaez-Tapia und Vanderbei-Shanno, wobei Argaez-Tapia der Default ist. Bei NormFmu wird die zu optimierende Funktion deutlich häufiger aufgerufen als bei den beiden anderen Optionen, sodass diese Wahl wohl nicht empfehlenswert ist.

**setConstraintTolerance** echte Constraint-Toleranz (**nur in CAST-Fork**)

Da es auf andere Art und Weise nicht gelang, bei der Optimierung die Constraints auch tatsächlich konstant zu halten, wurde in den QNIPS-Optimizer von OPT++ diese Funktion eingebaut. Nach erfolgreichem Überprüfen eines Optimierungsschrittes über die Merit-Funktion, wird außerdem getestet, ob die Constraints erfüllt sind, also die Constraint-Funktionen nicht größer sind als der hier angegebene Wert. Weichen sie stärker ab, so wird der Schritt nicht akzeptiert.
