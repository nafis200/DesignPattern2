<!-- Adapter work -->

মানে: যদি তোমার কাছে পুরানো system/class থাকে যা নতুন system এর সাথে match করে না, Adapter সেটা compatible করে দেয়।

<!-- 2 ta incompetetive interface eksathe kaj korar process -->

using System;
using System.Xml.Linq;


public interface IDataProcessor
{
    void ProcessData(string data);
}

public class JsonDataProcess : IDataProcessor
{
    public void ProcessData(string jsonData)
    {
        Console.WriteLine("Processing JSON Data:");
        Console.WriteLine(jsonData);
    }
}

public class XmlDataProvider
{
    public string GetXmlData()
    {
        XDocument xmlDoc = new XDocument(
            new XElement("user",
                new XElement("name", "Nafis"),
                new XElement("age", "25")
            )
        );

        return xmlDoc.ToString();
    }
}

public class XmlToJsonAdapter : IDataProcessor
{
    private readonly XmlDataProvider xmlDataProvider;

    public XmlToJsonAdapter(XmlDataProvider xmlDataProvider)
    {
        this.xmlDataProvider = xmlDataProvider;
    }

    public void ProcessData(string data)
    {
        string xmlData = xmlDataProvider.GetXmlData();
        XDocument xmlDoc = XDocument.Parse(xmlData);

        // string jsonData = JsonConvert.SerializeXNode(xmlDoc);

        string jsonData = "";

        Console.WriteLine("Converted JSON:");
        Console.WriteLine(jsonData);
    }
}

class Program
{
    static void Main(string[] args)
    {
        XmlDataProvider xmlProvider = new XmlDataProvider();
        IDataProcessor adapter = new XmlToJsonAdapter(xmlProvider);
        adapter.ProcessData("");
    }
}