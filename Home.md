Tello Sdk: https://dl-cdn.ryzerobotics.com/downloads/Tello/Tello%20SDK%202.0%20User%20Guide.pdf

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

GetVideoImage Returns byte[] encoded in h264