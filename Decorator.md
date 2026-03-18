<!-- head first deisgn pattern -->

existing object structure change na kore tar sathe more functionallity add korar process


using System;

public interface ICoffee
{
    string GetDescription();
    Double GetCost();
}

public class SimpleCoffee: ICoffee
{
    public string GetDescription()
    {
        return "simple coffee";
    }

    public Double GetCost()
    {
        return 100;
    }
}

public abstract class CoffeeDecorator : ICoffee
{
    public ICoffee decetorCoffee;

    public CoffeeDecorator(ICoffee decetorCoffee)
    {
        this.decetorCoffee = decetorCoffee;
    }
     public virtual string GetDescription()
    {
        return decetorCoffee.GetDescription();
    }

    public virtual Double GetCost()
    {
        return decetorCoffee.GetCost();
    }
}

public class MilkDectretor : CoffeeDecorator
{
   public MilkDectretor(ICoffee coffee):base(coffee)
    {
        
    }   
    public override string GetDescription()
    {
        return decetorCoffee.GetDescription() + "Milk";
    }

    public override double GetCost()
    {
        return decetorCoffee.GetCost() * 100;
    }
}


public class SugarDectretor : CoffeeDecorator
{
   public SugarDectretor(ICoffee coffee):base(coffee)
    {
        
    }   
    public override string GetDescription()
    {
        return decetorCoffee.GetDescription() + "Sugar";
    }

    public override double GetCost()
    {
        return decetorCoffee.GetCost() * 50;
    }
}

class Program
{
    static void Main(string[] args)
    {
        ICoffee coffee = new SimpleCoffee();

        Console.WriteLine($"{coffee.GetDescription()} - {coffee.GetCost()}");

        coffee = new MilkDectretor(coffee);

        Console.WriteLine($"{coffee.GetDescription()} - {coffee.GetCost()}");

        coffee = new SugarDectretor(coffee);

        Console.WriteLine($"{coffee.GetDescription()} - {coffee.GetCost()}");
    }
}