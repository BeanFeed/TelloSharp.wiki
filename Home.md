Code Example:

    namespace Program;

    class Program
    {
	    static void Main()
	    {
		Tello drone = new Tello();
		drone.Connect();
		drone.Takeoff();
		drone.Forward();
		drone.Land();
		drone.End();
	    }
	}

