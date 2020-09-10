# How does the Code Work?

In this code we consider master and a single slave .The Master will send 7-bit address along with RW bit on the SDA line and the corresponding slave will respond back with an ACK bit. After that Master will send the register address which will be acknowledged by the slave with an ACK bit. Then the slave will send the 8-bit data from the received register to the Master.<br>
After receiving the data, Master will respond back with ACK bit and after a Clock Cycle the I2C operation will end with the STOP bit.<br>
The SCL line changes only when SDA is stable. The testbench acts as a supervisor which provides a clock signal to Master. The Master is connected to the slave only with SDA and SCL line.<br>
The SDA has to be an inout line or else it won't be a proper I2C model, despite serving the same functionality.Inout command should only be used using a tri-state buffer.<br> 
[coded as: x <= direction?data:1'bZ;]<br>

# VERILOG CODE
## Part 1 : Code for Slave

module SLAVE(<br>
    inout sda, <br>                                     //*The SDA has to be an inout line *//
    input scl<br>
    );<br>

parameter [6:0] address = 7'b1101001;<br>
reg [7:0] temp = 8'bx;<br>
reg [6:0] s_add;<br>
parameter [6:0] register = 7'b1001010;<br>
reg[7:0] array[0:75];<br>
reg[7:0] array2[0:75];<br>
reg ack;<br>
reg scl2;<br>
reg [7:0]x;<br>

initial begin<br>
scl2 <= 0;<br>
x = 0;<br>
array[74] = 8'b00011101;<br>
end<br>

always @(negedge scl)<br>
begin<br>
	ack <= sda;<br>
#1 forever #2 scl2 = !scl2;<br>
end<br>

reg alpha = 0;<br>
reg direction = 0;<br>
integer n = 1;<br>
assign sda = direction?alpha:1'bz;<br>

always @(negedge sda)<br>
begin<br>
   if(scl == 1 && n==30)<br>
		n = 1;<br>
end<br>

/*always @(negedge scl)begin<br>
	ack <= 0;<br>
	temp <= {temp,ack};<br>
end*/<br>

always @(negedge scl2)<br>
begin<br>
	if(n<=8)
                begin<br>
		temp <= {temp,sda};<br>
		n <= n + 1;<br>
		end<br>
        else if(n==9)<br>
	begin<br>
		temp = {temp,sda};<br>
		  if(temp[7:1]===address)<br>
		   begin<br>
			direction <= 1;<br>
			alpha <= 1;<br>
		   end<br>
                  else<br>
		  begin<br>
			direction <= 1;<br>
			alpha <= 0;<br>
		  end<br>
                //temp <= {temp,sda};<br>
		n <= n + 1;<br>
	 end<br>
        else if(n==10)<br>
	begin<br>
		if (temp[7:1] !== address)<br>
		begin<br>
			direction <= 0;<br>
			n <= 1;<br>
			end<br>
                else <br>
		begin<br>
			direction <= 0;<br>
			n <= n + 1;<br>
			end<br>
	end<br>
        else if(n>=11 && n<=17)<br>
	begin<br>
		s_add <= {s_add,sda};<br>
		n <= n+1;<br>
		end<br>
        else if(n==18)<br>
	begin<br>
		s_add = {s_add,sda};<br>
		direction <= 1;<br>
		if(s_add==register)<br>
			alpha <= 1;<br>
		else <br>
			alpha <= 0;<br>
		n <= n + 1;<br>
	end<br>
        else if (n==19)<br>
	begin<br>
		alpha <= 0;<br>
		x <= array[s_add];<br>
		n <= n + 1;<br>
		end<br>
        else if(n>=20 && n<=28)<br>
	begin<br>
		//alpha <= array[s_add][7];<br>
		//array[s_add] <= array[s_add]<<1;<br>
		alpha <= x[7];<br>
		x <= x<<1;<br>
		n <= n + 1;<br>
	end<br>
        else if(n==29)<br>
	begin<br>
		direction <= 0;<br>
	   n <= n + 1;<br>
		//array[74] <= array2[74];<br>
		end<br>
        else<br>
	ack = sda;<br>
//n <= n + 1;<br>
end<br>

endmodule


## Part 2 : Code for Master

module Master(sda,scl,clk);<br>
inout sda;<br>
input clk;<br>
output reg scl;<br>
reg scl2;<br>
reg ack;<br>
reg direction;<br>
reg alpha;<br>
reg [6:0] address;<br>
reg [7:0] temp;<br>
reg [7:0] temp_reserved;<br>
reg rw;<br>
reg[6:0] register;<br>
reg[6:0] reg_temp;<br>
reg a;<br>

initial begin<br>
	a = 0;<br>
	rw = 1;<br>
	scl = 1'b1;<br>
	scl2 = 1'b1;<br>
	direction = 1;<br>
	address = 7'b1101001;<br>
	register = 7'b1001010;<br>
	temp = {address,rw};<br>
	temp_reserved = {address,rw};<br>
	reg_temp = register;<br>
	alpha = 1;<br>
	#5 alpha = 0;<br>
	fork<br>
	#160 alpha <= 0;<br>
	#160 direction <= 1;<br>
	#162 left_bits <= 1;<br>
	join<br>
end<br>

always @(posedge clk)<br>
begin<br>
	if(a==0)<br>
		scl <= 1;<br>
	else if(a==1)<br>
		scl <= !scl;<br>
end<br>

always @(negedge sda)<br>
	a <= 1;<br>

always @(negedge clk)<br>
begin<br>
	if(sda == 0 && scl == 1)<br>
     forever #2 scl2 <= !scl2;<br>
end<br>

always @(sda)<br>
begin<br>
	if(scl==1'b1)<br> 
	begin<br>
		scl <= 1'b1;<br>
	end<br>
end<br>

integer left_bits = 1;<br>

always @(negedge scl2)<br>
begin<br>

if(left_bits <= 8)<br>
begin                                                                                   //*Sending Slave Address*//<br>
	alpha <= temp[7];<br>
	temp <= temp<<1;<br>
   left_bits <= left_bits + 1;<br>
end<br>

else if(left_bits == 9)<br>
begin                                                                                   //*Receive ACK bit from Slave*//
	direction <= 0;<br>
	ack <= sda;<br>
	left_bits <= left_bits + 1;<br>
end<br>

else if(left_bits == 10)<br>
begin <br>
	if(sda == 0)<br>
	begin	                                                       //*ACK = 1 Resend the Slave Address*//<br>
		left_bits <= 1;<br>
		direction <= 1;<br>
		temp <= temp_reserved;<br>
	end<br>
	else<br>
	begin					//*ACK = 0 Get Ready to send Register Address*//<br>
		direction <= 1;<br>
		alpha <= 0;<br>
		left_bits <= left_bits + 1;<br>
		end<br>
end<br>

else if(left_bits >=11 && left_bits <=17)<br>
   begin                                                                    //*Sending 7-bit Register Address*//<br>
          //if(left_bits <=17)begin<br>
		alpha <= reg_temp[6];<br>
		reg_temp <= reg_temp<<1;<br>
	//end<br>
	left_bits <= left_bits + 1;<br>
	end<br>

else if (left_bits >= 18 && left_bits <= 28)<br>
begin                                                                //*ACK from Slave and 8 bit Data from Slave*//<br>
	direction <=0;<br>
	left_bits <= left_bits + 1;<br>
	end<br>

else if(left_bits == 29)<br>
begin                                                                   //*ACK from Master *//<br>
	direction <= 1;<br>
	alpha <= 1;<br>
	left_bits <= left_bits + 1;<br>
	end<br>

else if(left_bits == 30)<br>
begin<br>
	alpha <= 0;<br>
	left_bits <= left_bits + 1;<br>
	end<br>

else if(left_bits == 31)<br>
begin                                                                            //** STOP Condition **//<br>
	#2 alpha <= 1;<br>
	//a <= 0;<br>
	left_bits <= left_bits + 1;<br>
end<br>

else if(left_bits == 32)<br>
begin                                                                            //** STOP Condition **//<br>
	a <= 0;<br>
	temp <= temp_reserved;<br>
	reg_temp <= register;<br>
	left_bits <= left_bits + 1;<br>
end<br>
//left_bits <= left_bits + 1;<br>
end<br>
assign sda = direction?alpha:1'bZ;<br>

SLAVE Sl1(sda,scl);<br>

Endmodule<br>

## Part 3 :Test Fixture

module test12c;<br>
	// Inputs<br>
	reg clk;<br>
        // Outputs<br>
	wire scl;<br>
        // Bidirs<br>
	wire sda;<br>
        // Instantiate the Unit Under Test (UUT)<br>
	Master uut (<br>
		.sda(sda),<br> 
		.scl(scl), <br>
		.clk(clk)<br>
	);<br>
        initial 
        begin<br>
		// Initialize Inputs<br>
		clk = 0;<br>
        end<br>
always #1 clk =( ~clk);<br>
      
endmodule<br>


