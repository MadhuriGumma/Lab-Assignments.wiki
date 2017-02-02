1. The project contains code for Odd word selection and printing in the file called outputFile.
2. It takes input as a text file and that file contains "," and "."
3. It contains 
file_input = inputFile.flatMap(line=>{line.split(" ").filter(_.nonEmpty)})
apply_filter = (file_input.filter(e=>e.stripPrefix(",").stripSuffix(",").trim.length%2 !=0))
file transformations and below actions are used

val console_data = stripped_data.collect()
in order to view the content of the RDD, in other words to output on the console we use collect()

stripped_data.saveAsTextFile("output")

this saves the output in the output folder in part files.