AbstractBrain was updated in Jan 2021 to include two new functions.<BR><BR>

moo

```bash
    // brainConnectome - a square map of input,output,hidden x input,output,hidden where each cell is the count of actual wires from T -> T+1
    // input and output should likely by input and output, hidden needs to be determined by the brain designer
    virtual std::vector<std::vector<int>> getConnectome() {
        return(std::vector<std::vector<int>>()); // if not defined by brain, return empty
    }
    virtual void saveConnectome(std::string fileName = "brainConnectome") {
        FileManager::writeToFile(fileName, "saveConnectome() not written for " + getType());
    }
```
moo

```bash
    // saveBrainStructure - save a file that somehow shows the structure of the brain - how this works is absolutly upto the brain designer.
    virtual void saveStructure(std::string fileName = "brainStructure") {
        FileManager::writeToFile(fileName, "saveBrainStructure() not written for " + getType());
    }
```
