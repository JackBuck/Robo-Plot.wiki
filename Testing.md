## Every function which does something should be tested.  

The most important thing to realise about tests is that they have 2 purposes.  
The first is to help you write the code in the first place.  
The second is to stop you breaking code later. 

This means that you should still test something even if it is obvious to you now that it works. When you come back later and try to refactor it for speed or to take a new variable. You can prove that you havent broken anything!


Here is a good guide to 
https://docs.python.org/3/library/unittest.html


In the project there is a file called Test all tests should be written in this file. (We may break this down later) 
I have written tests for the Motor class which should hopefully for a good model for future tests.


At the top of the function include the functionality needed for your test.

    import unittest
    from Motor import Motor
    from EmulatorGUI import GPIO
    import time

Each set of tests can be in their own class, this means we can run subsets of the tests. The class must derive from unittest.TestCase

    class MotorTest(unittest.TestCase):

Each test has its own function here. There are lots of different functions to use in tests that assert different things. [List of asserts](https://docs.python.org/3/library/unittest.html#assert-methods)    
Here is a simple test case which always passes. This control so we know the testing is working.   

        def testPass(self):
        self.failUnless(True)



This functions tests the construction of the motor class. Here I have only tested it with one set of inputs. For more complicated functions that need to have different behaviour for different inputs multiple tests might need to be written.

    def testConstructor(self):
        # Set GPIO mode.
        GPIO.setmode(GPIO.BCM)

        # Define inputs
        input_pins = [17, 22, 23, 24]
        input_sequence = [[1,0,1,0],[0,1,1,0],[0,1,0,1],[1,0,0,1]]
        input_rps = 10.0

        #Construct Motor
        a_motor = Motor(input_pins, input_sequence, input_rps)

        #Check motor has been assigned correctly
        output_pins = a_motor.GPIO_pins
        self.failUnlessEqual(input_pins, output_pins)
        output_rps = a_motor.rps
        self.failUnlessEqual(input_rps, output_rps)
        output_sequence = a_motor.sequence
        self.failUnlessEqual(input_sequence, output_sequence)
        self.failUnless(a_motor.Clockwise)

        GPIO.cleanup(self)

Notice how i have set up a hardcoded set of inputs and then used them in the bit of code I want to test. I then check the output is as expected using asserts.  


This test is a little more complicated as some calculations are needed to check this function is behaving as required. 

    def testStep(self):
        # Set GPIO mode.
        GPIO.setmode(GPIO.BCM)

        #Define and construct Motor
        input_pins = [17, 22, 23, 24]
        input_sequence = [[1, 0, 1, 0], [0, 1, 1, 0], [0, 1, 0, 1], [1, 0, 0, 1]]
        input_rps = 10.0
        a_motor = Motor(input_pins, input_sequence, input_rps)

        a_motor.step()

        # Check it works for 10 step cycles.
        for step in range(0,10):

            # Check each pin is correct after each step.
            for pin in range(0,4):

                current_pin = input_pins[pin]
                pin_status = GPIO.input(current_pin)
                current_step = step %4
                correct_status = (input_sequence[step %4][pin] == 1)
                self.failUnless(pin_status == correct_status)

            if a_motor.Clockwise:
                next_step = (step+1) % 4
            else:
                next_step = (step-1) % 4

            self.failUnless(a_motor.next_step == next_step)

            # Optional delay to visually see the changes.
            time.sleep(1)

            a_motor.step()


        GPIO.cleanup(self)
# You need to close the GPIO window to complete the tests.



#Running this runs all the tests and outputs their results.
def main():
    unittest.main()

if __name__ == '__main__':
    main()