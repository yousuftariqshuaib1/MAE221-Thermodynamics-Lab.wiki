```
%{
See this site for info on how to connect to 
serial pots in matlab:
https://www.mathworks.com/help/matlab/ref/serialport.html

NOTE: This should be called after flashing "setup.c"

TODO:
- Consider not reading to see if its connected all the time.
- Change the filter string for port filterring to os dependant strings
- Make it so it does not run the unimplemented methods if the 
  photon is not connected to the cloud
%}


% Creates the Photon class with all usual Photon commands inside. Added on
% code to help connect via Serial.
classdef Photon < IP_Photon
    %{
    properties 
        %port = "COM3";
        %baudrate = 9600;
    end
    %}
    
    % Gets properties of Photon (name, access token, and port)
    properties (SetAccess = protected, GetAccess = private)
        port; 
        p_serial;
        p_cleaner;
    end
    
    properties (Constant)
        %{
            This is a set of constants that link a photon side function
            to an integer.
        %}
        f_CONNECT = 1;
        f_GETPINMODE = 2;
        f_ISCONNECTED = 3;
        f_SETINPUT = 4;
        f_SETOUTPUT = 5;
        f_ANALOGREAD = 6;
        f_DIGITALREAD = 7;
        f_ANALOGWRITE = 8;
        f_DIGITALWRITE = 9;
        f_GETPIN = 10;
        f_DISCONNECT = 11;
    end

    methods
        %{
        NOTE(?): each function should send a command & args to the 
        photon, then wait for a response. All responses will (usually)
        be 8 bits long. An example of an exception is analog read,
        since analog pins have 12-bit resolution.

        NOTE: All pins should be given as strings of their names.
        %}
        
        % Creates Photon object
        function obj = Photon(name, accesstoken, port)
            obj = obj@IP_Photon(name, accesstoken);
            numarg = nargin;

            % If port isn't given, look for one. Finds COM port for Photon.
            % Doesn't work all the time.
            if numarg == 2
                % If Photon not connected or can't find serial port,
                % assumes you want to connect over internet.
                port = 'NOPORT';
                ports = seriallist;
                
                % Filter to 1 value
                if length([ports]) ~= 1
                    for c = length(ports):-1:1
                        if ~contains(ports(c), "COM")
                            ports(c) = [];
                        end
                    end
                end

                if length([ports]) == 1
                    % If ports has 1 option, assume that's the port you want
                    warning(strcat('No port given for particle device, using port "', ports,'"'))
                    if strcmp(input(strcat('Type:\n y if "',ports,'" is the device,\n n if not.'), 's'), 'y')
                        port = char(ports);
                        numarg = numarg + 1;
                    else
                        % Assume you just want internet if no port found.
                    end
                else
                    % Assume you just want internet if no port found.
                end
            end

            % Check if port is given
            if numarg == 3
                obj.port = port;
                % Check if the serial port is already open
                ports = instrfind('Port', port);
                if length(ports)
                    for p = ports
                        if strcmp(p.Status, 'open') & Photon.valid(p)
                            obj.p_serial = p;
                            break;
                        end
                    end
                end

                % Do this instead of just checking if need to reconnect
                % to stop error where its valid after this function.
                obj.serial_reconnect()
                
                if nargin == 2
                    % Assume you want to connect
                    obj.connect();
                end
            end
            
            % Make sure that it deletes on cleanup
            % obj.p_cleaner = onCleanup(@()obj.delete());
        end
        
        % Gets rid of object and closes the port.
        function delete(obj)
            try
                p = obj.p_serial;
                stopasync(p);
                fclose(p);
                delete(p);
            catch ME
                if ~strcmp(ME.identifier, 'MATLAB:serial:get:invalidOBJ')
                    if ~strcmp(ME.identifier, 'MATLAB:serial:stopasync:opfailed')
                        rethrow(ME);
                    end
                end
            end
        end
        
        % Try connect to the cloud
        function resp = connect(obj)
            if ~obj.isConnected()
                fwrite(obj.p_serial, obj.f_CONNECT, "uint8");
                while ~obj.p_serial.BytesAvailable
                    pause(1);
                end
            end
            resp = obj.isConnected()*1;
        end

        % Disconnect from wifi
        function resp = disconnect(obj)
            if obj.isConnected()
                fwrite(obj.p_serial, obj.f_DISCONNECT, "uint8");
                while ~obj.p_serial.BytesAvailable
                    pause(1);
                end
            end
            resp = obj.isConnected()*1;
        end

        %{ 
            check if photon is connected to cloud. This is a version
            of "getConnection@IP_Photon" that uses the serial connection
            and only returns a boolean rather than using ip and return
            connection info.
        %}
        function resp = isConnected(obj)
            % Check if connected
            if ~strcmp(obj.port, 'NOPORT')
                % Make sure it is valid
                if ~Photon.valid(obj.p_serial)
                    obj.serial_reconnect();
                end

                % Clear the serial in
                if obj.p_serial.BytesAvailable
                    fread(obj.p_serial, obj.p_serial.BytesAvailable, "uint8");
                end

                fwrite(obj.p_serial, obj.f_ISCONNECTED, "uint8");
                if fread(obj.p_serial, 1, "uint8")
                    resp = true;
                else
                    resp = false;
                end
            else
                % Assume you want the use the internet
                resp = true;
            end
        end

        %setInput pin
        function feedback = getPinMode(obj,pin)
            if obj.isConnected()
                feedback = getPinMode@IP_Photon(obj, pin);
            else
                % Send the command and arg to the photon
                fwrite(obj.p_serial, [obj.f_GETPINMODE, double(pin)], "uint8");

                % Get & use the response
                feedback = fread(obj.p_serial, 1, "uint8"); 
                if feedback == 1
                    fprintf('INPUT\n')
                else
                    fprintf('OUTPUT\n')
                end
            end
        end

        %setInput pin
        function feedback = setInput(obj,pin)
            if obj.isConnected()
                feedback = setInput@IP_Photon(obj, pin);
            else
                % Send the command and arg to the photon
                fwrite(obj.p_serial, [obj.f_SETINPUT, double(pin)], "uint8");

                % Get & use the response
                feedback = fread(obj.p_serial, 1, "uint8");
            end
        end
        
        %setOuput pin
        function feedback = setOutput(obj,pin)
            if obj.isConnected()
                feedback = setOutput@IP_Photon(obj, pin);
            else
                % Send the command and arg to the photon
                fwrite(obj.p_serial, [obj.f_SETOUTPUT, double(pin)], "int8");

                % Get & use the response
                feedback = fread(obj.p_serial, 1, "int8");
            end
        end
        
        % Reads the value of an analog pin returning a value of 0-3.33V
        function feedback = analogRead(obj,pin)
            if obj.isConnected()
                feedback = analogRead@IP_Photon(obj, pin);
            else
                % Make sure its an input pin
                obj.setInput(pin);

                % Send the command and arg to the photon
                fwrite(obj.p_serial, [obj.f_ANALOGREAD, double(pin)], "uint8");

                % Get & use the response
                feedback = fread(obj.p_serial, 1, "uint16"); %Read in as bit value
                feedback = feedback .* 3.33 ./ 2^12; %Convert from 12 bit value
            end
        end
        
        % Reads the value of a digital pin
        function feedback = digitalRead(obj,pin)
            if obj.isConnected()
                feedback = digitalRead@IP_Photon(obj, pin);
            else
                % Make sure its an input pin
                obj.setInput(pin);

                % Send the command and arg to the photon
                fwrite(obj.p_serial, [obj.f_DIGITALREAD, double(pin)], "uint8");

                % Get & use the response
                feedback = fread(obj.p_serial, 1, "uint8");
            end

            feedback = (feedback ~= 0) * 1
        end
        
        % Writes an analog voltage value to an analog pin
        function feedback = analogWrite(obj,pin,value)
            if obj.isConnected()
                feedback = analogWrite@IP_Photon(obj, pin, value);
            else
                if value<0.0 || value>3.33
                    warning('Analog voltage set outside range (0 to 3.33 V)!')
                else
                    value = round(value .* 255./3.33); %Convert to 8 bit value

                    % Make sure its an output pin
                    obj.setOutput(pin);

                    % Send the command and arg to the photon
                    fwrite(obj.p_serial, [obj.f_ANALOGWRITE, double(strcat(pin,',',int2str(value)))], "uint8");

                    % Get & use the response
                    feedback = fread(obj.p_serial, 1, "uint8"); %Read in as bit value
                    if (obj.p_serial.BytesAvailable)
                        feedback = bitshift(feedback, 8) + fread(obj.p_serial, 1, "uint8");
                    end
                end
            end

            feedback = feedback .* 3.33 ./ 255; % convert from 12 bit value
        end
        
        % Writes a 0 or 1 value to a digital pin
        function feedback = digitalWrite(obj,pin,value)
            if obj.isConnected()
                feedback = digitalWrite@IP_Photon(obj, pin, value);
            else
                % Make sure its an output pin
                obj.setOutput(pin);

                % Send the command and arg to the photon
                fwrite(obj.p_serial, [obj.f_DIGITALWRITE, double(strcat(pin,',',int2str(value)))], "uint8");

                % get & use the response
                feedback = fread(obj.p_serial, 1, "uint8");
            end
        end

        % Return whether a pin is an input or an output 
        function feedback = getPin(obj,pin)
            if obj.isConnected()
                feedback = getPin@IP_Photon(obj, pin);
            else
                % Send the command and arg to the photon
                fwrite(obj.p_serial, [obj.f_GETPIN, double(pin)], "uint8");

                % Get & use the response
                feedback = fread(obj.p_serial, 1, "uint8");
            end
        end

        %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
        %{
            Check IP_Photon for unimplemented methods. 
            Each of those may be used with the cloud but 
            not without.
        %}
        %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
    end
    
    % If serial connection get's lost.
    methods (Access = private)
        % Try to reconnect to serial.
        function serial_reconnect(obj, varargin)
            % Checks the port
            if ~strcmp(obj.port, 'NOPORT')
                ports = instrfind('Port', obj.port);

                val = false;
                if ismember(ports, obj.p_serial)
                    val = Photon.valid(obj.p_serial);
                end
                if ~val
                    % Delete the connection to the port
                    instrreset

                    % Tries to reconnect to the port.
                    obj.p_serial = serial(obj.port);
                    obj.p_serial.BaudRate = 9600;
                    fopen(obj.p_serial);
                end
            end
        end
    end

    methods (Static)
        function b = valid(p)
            b = false;
            try
                p.BytesAvailable;
                b = true;
            catch ME
                if ~strcmp(ME.identifier, 'MATLAB:serial:get:invalidOBJ')
                    rethrow(ME);
                end
            end
        end
    end
end
```