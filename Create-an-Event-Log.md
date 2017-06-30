The following code demonstrates how to create an arbitrary event-log. 

```php
<?php
require("Process.php");
require("Event.php");
require("TimeGenerator.php");
require("Cases.php");
require ("Energy.php");
require("XESCreator.php");

    $time = TimeGenerator::getTimeStamp("01.January.1993", "01.January.1993");

    $bohren = new Event("Bohren","MG1", 10, 100, "complete", "small");
    $schleifen = new Event("Schleifen","MG3", 2, 220, "complete", "middle");
    $lackieren = new Event("Lackieren","MG4", 2, 290, "complete", "middle");
    $schrauben = new Event("Schrauben","MG5", 2, 90, "complete", "small");
    $leimen = new Event("Leimen","MG6", 2, 150, "complete", "middle");
    $pruefen = new Event("Stabilitaet pruefen","MG7", 2, 20, "complete", "small");
    $pruefenScrap = new Event("Stabilitaet pruefen","MG7", 2, 22, "pi_abort", "small");


    $case1 = new Cases(0.3,$bohren, $schleifen, $lackieren, $schrauben, $pruefen);
    $case2 = new Cases(0.25, $schleifen, $lackieren, $leimen, $pruefen);
    $case3 = new Cases(0.1,$bohren, $schleifen, $schrauben, $pruefen);
    $case4 = new Cases(0.20, $schleifen, $leimen, $pruefen);
    /*Adding Scrap*/
    $case5 = new Cases(0.04, $schleifen, $lackieren, $leimen, $pruefenScrap);
    $case6 = new Cases(0.05, $schleifen, $leimen, $pruefenScrap);
    $case7 = new Cases(0.08,$bohren, $schleifen, $lackieren, $schrauben, $pruefenScrap);
    $case8 = new Cases(0.02, $bohren, $bohren, $schleifen, $schrauben, $pruefenScrap);

    $process = new Process(100,$time, $case1, $case2, $case3, $case4, $case5, $case6);

    /*This statement will show you the process data in the browser*/
    echo("<pre>");
    print_r($process->getProcess());
    echo("</pre>");

    $xesCreator = new XESCreator($process);
    $xesCreator->createXES();
?>
```